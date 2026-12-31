# Workflows

![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/exer7um/workflows?color=%232563EB&label=%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7)

Репозиторий с переиспользуемыми `workflows` и `actions`.

## Использование

Для использования необходимо создать обычный `workflow`-файл.

После создания какой-либо `job`, в ней указываем:

```yml
uses: ExEr7um/workflows/.github/workflows/<Название workflow>.yml@<Версия workflow>
```

### Пример

```yml
name: CI
on:
  pull_request:
    branches:
      - main
jobs:
  build:
    uses: ExEr7um/workflows/.github/workflows/build.yml@v0.1.0
```

### Выбор раннера

По умолчанию задачи выполняются на GitHub-hosted раннере `ubuntu-latest`. Чтобы запустить их на другом раннере, например self-hosted, передаем его метку в `runner`:

```yml
jobs:
  build:
    uses: ExEr7um/workflows/.github/workflows/frontend-build.yml@v0.13.0
    with:
      runner: self-hosted
```

`publish-npm` всегда выполняется на GitHub-hosted раннере: Trusted Publishing в npm не поддерживает self-hosted раннеры. `publish-vscode` подключается как шаг, поэтому раннер задает `runs-on` в вызывающем репозитории. Для него тоже указываем `ubuntu-latest`: публичным репозиториям, из которых публикуются расширения, self-hosted раннеры давать небезопасно.

### Публикация расширений VSCode

`publish-vscode` публикует расширение в VSCode Marketplace и Open VSX через Trusted Publishing, без токенов и секретов. Это composite action, а не `workflow`: VSCode Marketplace сверяет файл, которому принадлежит `job`, поэтому `job` должна быть описана в репозитории расширения. Например, в `.github/workflows/publish.yml`:

```yml
name: Публикация

on:
  workflow_run:
    workflows: [Release]
    types: [completed]

jobs:
  publish:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: ExEr7um/workflows/.github/actions/publish-vscode@v0.14.0
```

Action сам скачивает репозиторий, настраивает Bun и устанавливает зависимости. Сначала расширение публикуется в VSCode Marketplace, затем в Open VSX. Если первая публикация упала, вторая не запускается.

#### Скрипты

В корневом `package.json` расширения нужны скрипты `publish:vsce` и `publish:ovsx`:

```json
{
  "scripts": {
    "publish:ovsx": "ovsx publish --trusted-publishing --skip-duplicate",
    "publish:vsce": "vsce publish --oidc --skip-duplicate"
  }
}
```

- Нужны `@vscode/vsce` от `4.0.0` и `ovsx` от `1.1.0`.
- С `--skip-duplicate` упавшую `job` можно перезапустить: уже опубликованная версия пропускается. Например, если VSCode Marketplace принял версию, а Open VSX упал.
- Переменные `VSCE_PAT` и `OVSX_PAT` передавать нельзя: `vsce` с ними падает, а `ovsx` публикует по токену вместо Trusted Publishing.

#### Настройка маркетплейсов

В обоих маркетплейсах указываем владельца и название репозитория расширения, а также имя файла, который вызывает action, без пути: `publish.yml`. Если файл переименован, настройки нужно обновить. Окружение оставляем пустым, если в `job` не задан `environment`.

- **VSCode Marketplace**: на [странице управления](https://marketplace.visualstudio.com/manage) открываем издателя, затем `Trusted Publishing` → `Create`. Подробнее в [документации VSCode](https://code.visualstudio.com/api/working-with-extensions/publishing-extension).
- **Open VSX**: в [настройках](https://open-vsx.org/user-settings/trusted-publishers) открываем `Trusted Publishers` и выбираем namespace. Нужно быть его владельцем, а первую версию расширения опубликовать по токену: для несуществующего расширения настройка недоступна. Подробнее в [документации Open VSX](https://github.com/eclipse-openvsx/openvsx/wiki/Trusted-Publishing).

## Создание новых `workflow`

Создавать новый `workflow` необходимо в папке `.github/workflows`, вложенные папки не поддерживаются. Перед файлом необходимо указать префикс, если он относится только к части репозиториев, например `frontend-build.yml` или `backend-black.yml`.

В файле необходимо указать:

```yml
name: Название Workflow

on:
  workflow_call:
```

Для того, чтобы задать `inputs` и `secrets`, нужно их также указать в начале файла. Пример:

```yml
on:
  workflow_call:
    inputs:
      version:
        description: "Версия для package.json"
        required: true
        type: string
    secrets:
      GPG_PRIVATE_KEY:
        required: true
        description: "Ключ для подписи коммита"
```

После этого создается `jobs`, в котором всё указывается также, как и в обычном `workflow`.
