# Как создать репозиторий и сделать первый push

Пошаговая инструкция. Все команды выполняются в терминале на вашем компьютере.
Архив `pmo-dashboards-repo.zip` нужно сначала скачать и распаковать.

---

## Шаг 0. Подготовка (один раз)

Убедитесь, что установлен git:

```bash
git --version
```

Если не установлен — скачайте с https://git-scm.com (Windows/macOS) или
`sudo apt install git` (Linux).

Настройте имя и email (один раз на машине):

```bash
git config --global user.name "Сергей Иванов"
git config --global user.email "ваш@email.ru"
```

---

## Шаг 1. Распаковать пакет

Распакуйте `pmo-dashboards-repo.zip`. Внутри будет папка `pmo-dashboards-repo`
со структурой:

```
pmo-dashboards-repo/
├── README.md
├── .gitignore
├── dashboards/dashboard_KPI_PMO_Director_2026-05-27_interactive.html
└── exports/.gitkeep
```

Перейдите в эту папку в терминале:

```bash
cd путь/к/pmo-dashboards-repo
```

---

## Шаг 2. Инициализировать git и сделать первый коммит

```bash
git init
git add .
git commit -m "init: PMO dashboards repo — интерактивный KPI dashboard Директора PMO v1.1"
git branch -M main
```

На этом этапе у вас есть локальный репозиторий с историей. Удалённого пока нет.

---

## Шаг 3. Создать пустой репозиторий на GitHub

> Аккаунт и сам репозиторий создавайте вручную через сайт — это касается доступов
> и безопасности, поэтому делается под вашим контролем.

1. Зайдите на https://github.com и войдите (или зарегистрируйтесь).
2. Нажмите **New repository** (зелёная кнопка или `+` справа сверху).
3. Заполните:
   - **Repository name**: `pmo-dashboards`
   - **Visibility**: выберите **Private** (материалы внутренние, CEO-only).
   - **НЕ** ставьте галочки «Add README», «Add .gitignore», «Add license» —
     у вас они уже есть локально, иначе будет конфликт.
4. Нажмите **Create repository**.
5. На открывшейся странице скопируйте URL репозитория. Он выглядит так:
   - HTTPS: `https://github.com/ВАШ_ЛОГИН/pmo-dashboards.git`
   - или SSH: `git@github.com:ВАШ_ЛОГИН/pmo-dashboards.git`

---

## Шаг 4. Привязать удалённый репозиторий и запушить

```bash
git remote add origin https://github.com/ВАШ_ЛОГИН/pmo-dashboards.git
git push -u origin main
```

При первом push GitHub попросит авторизоваться:
- **HTTPS** — браузер откроет окно входа, либо потребуется Personal Access Token
  (Settings → Developer settings → Personal access tokens → ставите права `repo`).
  Обычный пароль от GitHub при push больше не принимается — нужен именно токен.
- **SSH** — потребуется заранее настроенный SSH-ключ
  (https://docs.github.com/ru/authentication/connecting-to-github-with-ssh).

> Пароли и токены вводите только вы сами в своём терминале/браузере.

После успешного push обновите страницу репозитория на GitHub — файлы появятся там.

---

## Дальнейшая работа: фиксация снапшотов KPI

Когда обновляете дашборд (отметили новые галочки):
1. В дашборде нажмите **⤓ Экспорт JSON**.
2. Положите скачанный файл в папку `exports/`.
3. Закоммитьте и запушьте:

```bash
git add exports/pmo_kpi_state_2026-06-30.json
git commit -m "snapshot: KPI на конец июня — score O2 вырос до 60%"
git push
```

Так в репозитории копится **история KPI по месяцам** — видно динамику,
можно показывать CEO «было / стало».

---

## Если что-то пошло не так

| Проблема | Команда / решение |
|---|---|
| Закоммитили лишний файл | `git rm --cached имя_файла`, затем коммит |
| Перепутали remote URL | `git remote set-url origin НОВЫЙ_URL` |
| `push` отклонён (non-fast-forward) | сначала `git pull --rebase origin main`, потом `git push` |
| Хотите посмотреть статус | `git status` |
| Хотите посмотреть историю | `git log --oneline` |

---

## Памятка по безопасности

- Репозиторий — **private**.
- В снапшоты и дашборды не попадают ФИО сотрудников в чувствительном контексте
  (assessment, саксессор) и данные заказчиков — при необходимости обезличивайте.
- Токены доступа GitHub не коммитьте в репозиторий никогда.
