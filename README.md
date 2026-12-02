# Absurdopedia-as-Code

Это репозиторий для настройки Абсурдопедии по методологии Infrastructure-as-Code (IaC) через программу Ansible.

## Использование

Чтобы скачать и обновить MediaWiki с движком, расширениями и скинами на тестовый сервер, а также сформировать настройки (`LocalSettings.php`), надо выполнить:

```bash
ansible-playbook playbook.yaml --inventory inventory_test.yaml
```

Для ПРОМ-сервера, соответственно, вместо `inventory_test.yaml` ввести `inventory_prod.yaml`.

С помощью опции `--tags TAG` можно выбрать конкретные этапы:

- `download` — скачать обновления движка, расширений и скинов
- `install` — установить уже скачанные версии
- `update_settings` — только сформировать файл `LocalSettings.php`

## Файлы

- `playbook.yaml` — сам плейбук с шагами
- `inventory_prod.yaml` — ПРОМ-хост и его настройки
- `inventory_test.yaml` — ТЕСТ-хост и его настройки
- `vars_common.yaml` — общие настройки, распространяющиеся на все хосты
- `templates/LocalSettings.php.j2` — шаблон настроек MediaWiki
- `templates/do_maintenance.j2` — шаблон скрипта регулярного техобслуживания
