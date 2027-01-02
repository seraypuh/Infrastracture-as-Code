# Отчёт ЛР 2

## Цель работы

Расширить свою Ansible-роль `opensearch` из первой лабораторной работы настройкой безопасности через Security REST API (TLS, ролевая модель, пользователи, `rolesmapping`, шаблон индекса для data stream `logs`, шифрование паролей) и покрыть её автотестами в Molecule.

# Что изменилось по сравнению с ЛР 1

В первой лабе OpenSearch ставился с флагом `DISABLE_SECURITY_PLUGIN: "true"` и работал по обычному HTTP без паролей. Во второй лабе это уже не подходит -- Security REST API (`/_plugins/_security/api/...`) работает только при включённом Security-плагине и настроенном TLS.

Кроме папки `roles/opensearch`, в `lab2/` добавились:
- `requirements.yml` -- зависимости Ansible-коллекций (`ansible.posix` и `community.docker` для Molecule);
- `group_vars/all/vault.yml` -- зашифрованный через Ansible Vault файл с паролями;
- `group_vars/all/vault.yml.example` -- пример структуры переменных без реальных паролей;
- `roles/opensearch/molecule/default/` -- конфигурация и автотесты Molecule.

`inventory.ini` обновлён под новый сервер:

```ini
[opensearch]
212.34.146.190 ansible_user=root
```

# Безопасное хранение паролей (Ansible Vault)

По условию пароли нельзя хранить в открытом виде. Поэтому из `defaults/main.yml` все пароли были убраны, а реальные значения вынесены в `group_vars/all/vault.yml` и зашифрованы командой:

```bash
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
ansible-vault encrypt group_vars/all/vault.yml
```

Внутри зашифрованного `group_vars/all/vault.yml` лежит только шифротекст AES-256, поэтому его можно спокойно коммитить в Git:

```text
$ANSIBLE_VAULT;1.1;AES256
33363936656438316663656565636361373763616266646661396365363434333033316439623537
3366323437663164653933663561393563386564356666620a336662376262613261656463636365
...
```

А в задачах, где фигурируют пароли, проставлено `no_log: true`, чтобы они не выводились в терминал при запуске или ошибках. Для Molecule пароли передаются через переменные окружения (`lookup('env', ...)`).

# Изменения в роли

### defaults/

В `defaults/main.yml` остались только настраиваемые параметры (версии, порты, имена пользователей и ролей, настройки data stream `logs`), без самих JSON-описаний ролей и маппингов -- их вынес в отдельные Jinja2-шаблоны в `templates/`. Пароли подтягиваются из переменных Vault / extra-vars.

#### Выжимка из `defaults/main.yml`:

```yaml
opensearch_admin_username: "admin"
# opensearch_admin_password — задаётся через Ansible Vault или extra-vars (-e)

opensearch_dashboards_username: "{{ opensearch_admin_username }}"
opensearch_dashboards_password: "{{ opensearch_admin_password }}"

opensearch_writer_username: "logs_writer"
opensearch_reader_username: "logs_reader"
opensearch_cluster_admin_username: "cluster_admin"

opensearch_writer_role_name: "logs_writer_role"
opensearch_reader_role_name: "logs_reader_role"
opensearch_cluster_admin_role_name: "cluster_admin_role"

opensearch_logs_data_stream_name: "logs"
opensearch_logs_read_pattern: "logs*"
opensearch_logs_template_name: "logs-data-stream-template"
opensearch_logs_index_shards: 1
opensearch_logs_index_replicas: 0
```

Небольшой нюанс, на который наткнулся во время тестов: у роли записи `logs_writer_role` в `cluster_permissions` добавлено одно право `indices:data/write/bulk`. В OpenSearch 3.8 одиночная запись документа в data stream внутри идёт через bulk-механизм, а Security-плагин проверяет `indices:data/write/bulk` именно на уровне кластера. При этом никаких прав на просмотр/управление кластером (`_cluster/health`, `_cluster/settings` и т.д.) или на чтение данных это право не даёт, а сама запись жёстко ограничена только data stream `logs` через `index_permissions`.

### vars/ и meta/

В `vars/main.yml` добавились технические пути для сертификатов, конфигов безопасности и DN-строки сертификатов:

```yaml
opensearch_certs_path: "{{ opensearch_config_path }}/certs"
opensearch_security_config_path: "{{ opensearch_config_path }}/opensearch-security"
opensearch_admin_dn: "CN=admin,OU=IT,O=Company,L=City,ST=State,C=RU"
opensearch_node_dn: "CN=opensearch-node,OU=IT,O=Company,L=City,ST=State,C=RU"
```

В `meta/main.yml` прописаны корректные `role_name: opensearch`, `namespace: seraypuh` и поддерживаемые платформы (без этого Molecule ругается на дефолтный `author: your name` с пробелом).

### templates/

#### `opensearch.yml.j2` -- включение Security, TLS и REST API

```yaml
cluster.name: {{ opensearch_cluster_name }}
node.name: {{ opensearch_node_name }}

discovery.type: {{ opensearch_discovery_type }}

network.host: {{ opensearch_network_host }}
http.port: {{ opensearch_http_port }}

plugins.security.disabled: false
plugins.security.allow_default_init_securityindex: true
plugins.security.restapi.roles_enabled:
  - "all_access"
  - "security_rest_api_access"

plugins.security.authcz.admin_dn:
  - '{{ opensearch_admin_dn }}'

plugins.security.nodes_dn:
  - '{{ opensearch_node_dn }}'

plugins.security.ssl.http.enabled: true
plugins.security.ssl.http.pemcert_filepath: certs/opensearch.pem
plugins.security.ssl.http.pemkey_filepath: certs/opensearch.key
plugins.security.ssl.http.pemtrustedcas_filepath: certs/root-ca.pem

plugins.security.ssl.transport.enabled: true
plugins.security.ssl.transport.pemcert_filepath: certs/opensearch.pem
plugins.security.ssl.transport.pemkey_filepath: certs/opensearch.key
plugins.security.ssl.transport.pemtrustedcas_filepath: certs/root-ca.pem
plugins.security.ssl.transport.enforce_hostname_verification: false
```

Тут важно было добавить `plugins.security.restapi.roles_enabled` -- без этого Security REST API по умолчанию закрыт даже для `admin` и отдаёт `403`. А `allow_default_init_securityindex: true` позволяет OpenSearch самому инициализировать индекс `.opendistro_security` из `/etc/opensearch/opensearch-security/` при первом запуске.

#### `internal_users.yml.j2` -- начальный пользователь `admin`

```yaml
---
_meta:
  type: "internalusers"
  config_version: 2

admin:
  hash: "{{ opensearch_admin_password_hash }}"
  reserved: true
  backend_roles:
    - "admin"
  description: "Built-in OpenSearch admin user"
```

#### `heap.options.j2` -- настройки JVM

```text
-Xms{{ opensearch_heap_size }}
-Xmx{{ opensearch_heap_size }}
-XX:-UseContainerSupport
```

Флаг `-XX:-UseContainerSupport` пришлось добавить после отладки в Molecule: в OpenSearch 3.8 встроенный Java-агент `opensearch-agent.jar` внутри Docker-контейнера блокирует чтение `/sys/fs/cgroup/docker/.../memory.max` (`SecurityException`), из-за чего OpenSearch видит `total physical memory [0]` и падает при старте. С этим флагом JVM берёт память напрямую из ОС, и всё работает одинаково стабильно и в Docker, и на обычном сервере.

#### `opensearch_dashboards.yml.j2` -- переключение Dashboards на HTTPS

```yaml
server.host: {{ opensearch_dashboards_server_host }}
server.port: {{ opensearch_dashboards_server_port }}

opensearch.hosts:
  - "https://{{ opensearch_network_host }}:{{ opensearch_http_port }}"
opensearch.ssl.verificationMode: none
opensearch.username: "{{ opensearch_dashboards_username }}"
opensearch.password: "{{ opensearch_dashboards_password }}"
```

#### Шаблоны для Security REST API и шаблона индекса (`templates/security/` и `templates/index_template_logs.json.j2`)

Все JSON-описания ролей, `rolesmapping` и шаблона индекса вынесены в отдельные Jinja2-шаблоны и подставляются в `ansible.builtin.uri` через `lookup('ansible.builtin.template', ...) | from_json`:
- `templates/security/roles/logs_writer_role.json.j2` -- роль записи только в data stream `logs`;
- `templates/security/roles/logs_reader_role.json.j2` -- роль чтения только индексов `logs*`;
- `templates/security/roles/cluster_admin_role.json.j2` -- роль администратора кластера без доступа к данным индексов;
- `templates/security/rolesmapping/logs_writer_role.json.j2`, `logs_reader_role.json.j2`, `cluster_admin_role.json.j2` -- маппинг пользователей на роли;
- `templates/index_template_logs.json.j2` -- шаблон индекса для data stream `logs`.

Пример шаблона роли записи (`templates/security/roles/logs_writer_role.json.j2`):

```json
{
  "cluster_permissions": [
    "indices:data/write/bulk"
  ],
  "index_permissions": [
    {
      "index_patterns": [
        "{{ opensearch_logs_data_stream_name }}"
      ],
      "allowed_actions": [
        "indices:admin/auto_configure",
        "indices:admin/create",
        "indices:admin/mapping/put",
        "indices:data/write/index",
        "indices:data/write/bulk*"
      ]
    }
  ],
  "tenant_permissions": []
}
```

### tasks/

В `tasks/main.yml` теперь подключены все этапы роли по порядку:

```yaml
---
- name: Validate required variables and secrets
  ansible.builtin.import_tasks: validate.yml

- name: Prepare system and repositories
  ansible.builtin.import_tasks: prerequisites.yml

- name: Install and configure OpenSearch
  ansible.builtin.import_tasks: opensearch.yml

- name: Install and configure OpenSearch Dashboards
  ansible.builtin.import_tasks: dashboards.yml

# Тут начинается лаба 2

- name: Configure index templates for data streams
  ansible.builtin.import_tasks: index_templates.yml

- name: Configure OpenSearch security via REST API
  ansible.builtin.import_tasks: security_api.yml
```

Кратко по новым и доработанным файлам задач:

1. **`validate.yml`** -- сразу в начале проверяет через `ansible.builtin.assert`, что все 4 пароля переданы и не пустые (fail-fast, чтобы не падать на середине установки).
2. **`prerequisites.yml`** -- добавлен пакет `openssl`, а задача `Update APT package cache` теперь запускается только когда реально добавился новый репозиторий (`when: opensearch_repo.changed or opensearch_dashboards_repo.changed`). В первой лабе `apt update` давал `changed=1` при каждом повторном запуске, а теперь роль полностью идемпотентна (`changed=0`).
3. **`tls.yml`** -- генерирует через `openssl` Root CA, сертификат узла (с SAN `DNS:localhost,IP:127.0.0.1`) и админский сертификат. Приватные ключи создаются в формате PKCS#8 (`openssl genpkey`), везде указан `creates:` для идемпотентности и права `0600`/`0644`.
4. **`opensearch.yml`** -- убран `DISABLE_SECURITY_PLUGIN: "true"`, подключён `tls.yml`. Хэш пароля `admin` генерируется встроенной утилитой `hash.sh` один раз и кэшируется в `/etc/opensearch/certs/.admin_hash` (`0600`), потому что bcrypt каждый раз даёт случайную соль и иначе ломалась бы идемпотентность. Также добавлен systemd drop-in (`Type=simple`, `TimeoutStartSec=300`) и проверка готовности API уже по `https://127.0.0.1:9200/` с авторизацией.
5. **`index_templates.yml`** -- создаёт шаблон индекса для data stream `logs` из `templates/index_template_logs.json.j2`:

```yaml
- name: Create index template for logs data stream
  ansible.builtin.uri:
    url: "https://127.0.0.1:{{ opensearch_http_port }}/_index_template/{{ opensearch_logs_template_name }}"
    method: PUT
    validate_certs: false
    force_basic_auth: true
    url_username: "{{ opensearch_admin_username }}"
    url_password: "{{ opensearch_admin_password }}"
    headers:
      Content-Type: "application/json"
    body_format: json
    body: "{{ lookup('ansible.builtin.template', 'index_template_logs.json.j2') | from_json }}"
    status_code: [200]
  changed_when: logs_template_check.status == 404
  no_log: true
```

Реплик поставлено `0`, потому что на single-node кластере с `1` репликой статус сразу бы упал в `yellow`.

6. **`security_api.yml`** -- создаёт трёх пользователей (`internalusers`), три роли (`roles`) и связывает их через `rolesmapping` по Security REST API, рендеря тела запросов из шаблонов в `templates/security/`. Для идемпотентности стоит `changed_when: result.status == 201` (при создании OpenSearch отдаёт `201`, при повторном запуске `200`).

# Проверка на удалённом сервере

Развернул роль на чистом арендованном сервере (`212.34.146.190`) командой с запросом пароля от Ansible Vault:

```bash
ansible-playbook playbook.yml --ask-vault-pass
```

Первый запуск прошёл без единой ошибки (`ok=46, changed=38, failed=0`):

![Первый запуск playbook](media/1.png)

Сразу проверил идемпотентность повторным запуском той же команды -- теперь `changed=0` (даже без лишнего `apt update`, как было в ЛР 1):

![Проверка идемпотентности](media/2.png)

Далее подключился на сервер по SSH и проверил:
- `GET /_cluster/health` от `admin` по HTTPS -- кластер в статусе `green`, 1 нода, 5 активных шардов;
- запрос без авторизации `https://127.0.0.1:9200/` -- возвращается `HTTP/2 401` (`OpenSearch Security`), значит доступ без логина закрыт;

![Проверка health и 401](media/3.png)

- `GET /_index_template/logs-data-stream-template` -- шаблон на месте, настроен `data_stream` для паттерна `logs`, 1 шард, 0 реплик и поле `@timestamp` типа `date`:

![Проверка шаблона индекса](media/4.png)

Прокинул SSH-туннель `ssh -L 5601:127.0.0.1:5601 root@212.34.146.190` и зашёл в OpenSearch Dashboards под учёткой `admin` -- интерфейс работает и авторизация прошла:

![OpenSearch Dashboards](media/5.png)

# Автотесты в Molecule

Для автоматического тестирования роли настроил сценарий `default` в `roles/opensearch/molecule/default/`.

### `molecule.yml`

Используется драйвер `docker` и systemd-образ `geerlingguy/docker-ubuntu2204-ansible:latest`:

```yaml
---
driver:
  name: docker
platforms:
  - name: opensearch-instance
    image: geerlingguy/docker-ubuntu2204-ansible:latest
    pre_build_image: true
    privileged: true
    cgroupns_mode: host
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    command: /lib/systemd/systemd
provisioner:
  name: ansible
  env:
    ANSIBLE_ROLES_PATH: "${MOLECULE_PROJECT_DIRECTORY}/.."
  config_options:
    defaults:
      callbacks_enabled: profile_tasks
  inventory:
    host_vars:
      opensearch-instance:
        opensearch_heap_size: "512m"
verifier:
  name: ansible
scenario:
  test_sequence:
    - destroy
    - syntax
    - create
    - converge
    - idempotence
    - verify
    - destroy
```

### `converge.yml`

Запускает роль `opensearch`, забирая пароли из переменных окружения:

```yaml
---
- name: Converge
  hosts: all
  become: true
  vars:
    opensearch_admin_password: "{{ lookup('env', 'OPENSEARCH_ADMIN_PASSWORD') }}"
    opensearch_writer_password: "{{ lookup('env', 'OPENSEARCH_WRITER_PASSWORD') }}"
    opensearch_reader_password: "{{ lookup('env', 'OPENSEARCH_READER_PASSWORD') }}"
    opensearch_cluster_admin_password: "{{ lookup('env', 'OPENSEARCH_CLUSTER_ADMIN_PASSWORD') }}"
  roles:
    - role: opensearch
```

### `verify.yml` -- что проверяют 4 тестовых сценария

1. **Сценарий 0 (корректность работы после установки):**
   - systemd-сервисы `opensearch.service` и `opensearch-dashboards.service` имеют статус `running` и `enabled` (автозапуск);
   - анонимный запрос к `https://127.0.0.1:9200/` отбивается с кодом `401` (Security-плагин реально включён);
   - `GET /_cluster/health` от `admin` возвращает `green`/`yellow` и `number_of_nodes == 1`;
   - шаблон `logs-data-stream-template` существует и описывает `data_stream` для `logs`;
   - OpenSearch Dashboards отвечает на `http://127.0.0.1:5601/api/status`.
2. **Сценарий 1 (`logs_writer`):**
   - запись документа `POST /logs/_doc?refresh=wait_for` с `@timestamp` -> `201 Created`, `result == "created"`, документ попадает в backing-индекс `.ds-logs-*`;
   - попытка поиска `GET /logs/_search` -> `403 Forbidden`;
   - попытка посмотреть `GET /_cluster/health` -> `403 Forbidden`.
3. **Сценарий 2 (`logs_reader`):**
   - поиск `GET /logs*/_search` -> `200 OK`, среди результатов найден именно документ из сценария 1;
   - попытка записи `POST /logs/_doc` -> `403 Forbidden`;
   - попытка удаления `DELETE /_data_stream/logs` -> `403 Forbidden`;
   - попытка прочитать индекс `other-index` вне `logs*` (предварительно созданный от `admin`) -> `403 Forbidden`.
4. **Сценарий 3 (`cluster_admin`):**
   - `GET /_cluster/settings` -> `200 OK`;
   - `PUT /_cluster/settings` (обновление transient-параметра) -> `200 OK`;
   - `GET /_cluster/health` -> `200 OK`;
   - `GET /` -> `200 OK` и версия совпадает с `3.8.0`;
   - попытки прочитать `GET /logs*/_search` и записать `POST /logs/_doc` -> `403 Forbidden`.

### Запуск и результаты тестов Molecule

```bash
cd lab2/roles/opensearch
export OPENSEARCH_ADMIN_PASSWORD='<admin_pass>'
export OPENSEARCH_WRITER_PASSWORD='<writer_pass>'
export OPENSEARCH_READER_PASSWORD='<reader_pass>'
export OPENSEARCH_CLUSTER_ADMIN_PASSWORD='<cluster_admin_pass>'

molecule test
```

Результат проверки идемпотентности (`molecule idempotence`):

```text
INFO     [default > idempotence] Executed: Successful
INFO     Molecule executed 1 scenario (1 successful)

SCENARIO RECAP
default                   : actions=1  successful=1  disabled=0  skipped=0  missing=0  failed=0
```

Результат прогона всех 4 сценариев (`molecule verify`):

```text
PLAY [Verify OpenSearch installation and RBAC] *********************************

TASK [[Scenario 0] Gather systemd service facts] *******************************
ok: [opensearch-instance]
TASK [[Scenario 0] Verify opensearch and opensearch-dashboards services are running and enabled]
ok: [opensearch-instance] => {"changed": false, "msg": "All assertions passed"}
TASK [[Scenario 0] Verify unauthenticated request is rejected (Security plugin active)]
ok: [opensearch-instance]
TASK [[Scenario 0] Check cluster health via admin] *****************************
ok: [opensearch-instance]
TASK [[Scenario 0] Assert cluster health is green/yellow and single node is active]
ok: [opensearch-instance] => {"changed": false, "msg": "All assertions passed"}
TASK [[Scenario 0] Verify logs data stream index template exists] **************
ok: [opensearch-instance]
TASK [[Scenario 0] Assert index template configures data_stream for logs] ******
ok: [opensearch-instance] => {"changed": false, "msg": "All assertions passed"}
TASK [[Scenario 0] Verify OpenSearch Dashboards HTTP endpoint responds] ********
ok: [opensearch-instance]
TASK [[Scenario 1] Write document to data stream logs as writer] ***************
ok: [opensearch-instance]
TASK [[Scenario 1] Assert document was created in logs data stream] ************
ok: [opensearch-instance] => {"changed": false, "msg": "All assertions passed"}
TASK [[Scenario 1] Attempt search in logs as writer (must be forbidden)] *******
ok: [opensearch-instance]
TASK [[Scenario 1] Attempt cluster health check as writer (must be forbidden)] ***
ok: [opensearch-instance]
TASK [[Scenario 2] Search in logs* as reader] **********************************
ok: [opensearch-instance]
TASK [[Scenario 2] Assert document written in Scenario 1 is returned] **********
ok: [opensearch-instance] => {"changed": false, "msg": "All assertions passed"}
TASK [[Scenario 2] Attempt to write document to logs as reader (must be forbidden)]
ok: [opensearch-instance]
TASK [[Scenario 2] Attempt to delete logs data stream as reader (must be forbidden)]
ok: [opensearch-instance]
TASK [[Scenario 2] Create non-logs test index as admin for negative read test] ***
ok: [opensearch-instance]
TASK [[Scenario 2] Attempt to read index outside logs* as reader (must be forbidden)]
ok: [opensearch-instance]
TASK [[Scenario 3] Get cluster settings as cluster_admin] **********************
ok: [opensearch-instance]
TASK [[Scenario 3] Update transient cluster setting as cluster_admin] **********
ok: [opensearch-instance]
TASK [[Scenario 3] Get cluster health as cluster_admin] ************************
ok: [opensearch-instance]
TASK [[Scenario 3] Check OpenSearch version as cluster_admin] ******************
ok: [opensearch-instance]
TASK [[Scenario 3] Assert OpenSearch version matches expected] *****************
ok: [opensearch-instance] => {"changed": false, "msg": "All assertions passed"}
TASK [[Scenario 3] Attempt to read logs* as cluster_admin (must be forbidden)] *
ok: [opensearch-instance]
TASK [[Scenario 3] Attempt to write to logs as cluster_admin (must be forbidden)]
ok: [opensearch-instance]

PLAY RECAP *********************************************************************
opensearch-instance        : ok=26   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     [default > verify] Executed: Successful
INFO     Molecule executed 1 scenario (1 successful)
```

# Заключение

Во второй лабораторной работе роль `opensearch` стала полноценной: добавились TLS-сертификаты, включённый Security-плагин, Ansible Vault, шаблон для data stream `logs` и разграничение прав по ролям через Security REST API.

Понравилось тестировать роль через Molecule -- можно проверять и идемпотентность, и все сценарии RBAC локально в Docker, не тратя лишний раз деньги на переустановку арендованных серверов. Правда, пришлось повозиться с особенностями OpenSearch 3.8 в Docker (`-XX:-UseContainerSupport` из-за `opensearch-agent.jar` и право `indices:data/write/bulk` для data stream), но зато потом на реальном сервере всё развернулось с первого раза и с `changed=0` на повторном прогоне.
