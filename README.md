# Ansible Role: Webserver

Роль для автоматической установки и настройки веб-сервера Nginx.

## Поддерживаемые ОС

- Ubuntu 22.04
- Rocky Linux 9

## Требования

- Ansible Core >= 2.15
- Коллекция ansible.posix

## Переменные роли

| Переменная | Значение по умолчанию |
|---|---|
| webserver_port | 80 |
| webserver_root | /var/www/webserver |
| webserver_server_name | inventory_hostname |
| webserver_site_title | Hello from Ansible |
| webserver_gzip | true |

## Пример использования

```yaml
---
- name: Web servers
  hosts: web
  become: true
  roles:
    - webserver
```

## Автор

Красильникова Арина Александровна

## Лицензия

MIT
