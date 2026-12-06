# Учебный стенд

VM: 192.168.0.218; SSH: devops, порт 2222.
Образ: ghcr.io/vlplay021/devops-ci-app.
Деплой фиксируется по полному SHA; /health возвращает status=ok.

## Ansible

Управляющий узел — Linux с Ansible Core 2.16.20, управляемый — Ubuntu 22.04 amd64.
Проект находится в ansible/. Inventory bootstrap/prod использует devops по уже установленному ключу, порт 2222.
Роли: base — пакеты и Docker; ssh — ключ, sudo и UFW; nginx — reverse proxy; app — образ, контейнер и health.
Исходный проверенный SHA: 11e02128bab50503769a12bfd2d77540346217b5.
Образ публичный: ghcr.io/vlplay021/devops-ci-app. Порт приложения: 127.0.0.1:5003 → 5000; внешний HTTP: 80.
Подготовка: ansible-galaxy collection install -r requirements.yml.
Запуск из ansible/: ansible-playbook site.yml; аудит: ansible-playbook verify.yml.
В CI версия передаётся через ansible-playbook site.yml -e "app_tag=${GITHUB_SHA}".
Переменные group_vars/all.yml после фиксации не редактируются.
Существующие сайты devops.local и kv.devops.local, HTTPS и прежние контейнеры сохраняются.
