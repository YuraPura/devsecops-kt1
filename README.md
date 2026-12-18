# Ansible для Ubuntu

Каждый сценарий запускается отдельно. Нужен тестовый сервер Ubuntu с доступом по SSH и sudo. На управляющей машине установи Ansible и passlib.

```sh
sudo apt update
sudo apt install ansible python3-passlib
ansible-galaxy collection install ansible.posix community.general community.postgresql
```

В файле hosts замени адрес и имя пользователя. Проверь подключение командой `ansible web -m ping`. Если sudo запрашивает пароль, добавляй к команде запуска флаг `-K`.

Команды слева выполняются из папки проекта, проверки справа — на сервере.

| Запуск | Что проверить |
|---|---|
| `ansible-playbook 01_nginx_install.yml` | `curl localhost` выводит «Nginx работает» |
| `ansible-playbook 02_cm_user.yml` | Ввести пароль для sudo. Проверить `id newadmin` и вход по ключу с управляющей машины через `ssh newadmin@адрес` |
| `ansible-playbook 03_update.yml` | После обновления сервер перезагрузится. Проверить `uptime -s` |
| `ansible-playbook 04_backup.yml` | `sudo ls /var/backups/config` показывает копии hosts и nginx.conf с датой |
| `ansible-playbook 05_service.yml -e action=restarted` | `systemctl status nginx`. Для остановки и запуска есть stopped и started |
| `ansible-playbook 06_firewall.yml` | `sudo ufw status verbose` показывает правила для SSH и HTTP |
| `ansible-playbook 07_postgres.yml` | `sudo -u postgres psql -d lab -c 'SELECT current_database();'` возвращает lab |
| `ansible-playbook 08_deploy.yml` | `curl localhost` показывает «Привет из Git» |
| `ansible-playbook 09_line.yml` | `curl localhost` показывает «Страница обновлена» |
| `ansible-playbook 09_sysctl.yml` | `sysctl net.core.somaxconn vm.swappiness` выводит 4096 и 20 |
| `ansible-playbook 10_monitoring.yml` | Через 15 секунд `curl 'localhost:9090/api/v1/query?query=up'` показывает 1 для node |

Для второго сценария нужен открытый ключ ~/.ssh/id_ed25519.pub. Если SSH работает на другом порту, укажи ansible_port в hosts перед настройкой UFW. Сценарии 04, 05 и 08 требуют установленного nginx. Для 09_line сначала запусти 08_deploy.
