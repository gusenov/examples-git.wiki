| ?                                                            | GitHub | GitLab | Bitbucket | Helix TeamHub | JetBrains Space |
| ------------------------------------------------------------ | ------ | ------ | --------- | ------------- | --------------- |
| Wiki в приватных репозиториях БЕСПЛАТНО                      | NO     | YES    | YES       |               |                 |
| Доступ к Wiki в публичных репозиториях только для участников |        | YES    |           |               |                 |
| Сокрытие редактирования Wiki в активности                    | YES    | NO     |           |               |                 |
| Пропуск Wiki при форке репозитория                           | YES    |        |           |               |                 |
| Как называется отображаемая ветка в Wiki репозитории         | master | main   | master    | master        |                 |

# Структура

- GitHub: ```USERNAME > (REPOSITORY* > WIKI) | PROJECT*```
  - https://github.com/USERNAME
     - https://github.com/USERNAME/REPOSITORY
        - https://github.com/USERNAME/REPOSITORY/WIKI (вики на репозиторий)
     - https://github.com/users/USERNAME/projects/PROJECT_NO (можно прилинковать репозитории)
- GitLab: ```USERNAME > PROJECT/REPOSITORY* > WIKI```
   - https://gitlab.com/USERNAME
      - https://gitlab.com/USERNAME/PROJECT
         - https://gitlab.com/USERNAME/PROJECT/-/wikis/home (вики на репозиторий)
- Bitbucket: ```USERNAME > PROJECT* > REPOSITORY* > WIKI```
   - https://bitbucket.org/USERNAME/
      - https://bitbucket.org/USERNAME/workspace/projects/PROJECT_KEY
         - https://bitbucket.org/USERNAME/REPOSITORY (в проекте может быть много репозиториев)
            - https://bitbucket.org/USERNAME/REPOSITORY/wiki/Home (вики на репозиторий)
- Helix TeamHub: ```COMPANY > PROJECT* > REPOSITORY* | WIKI```
   - https://helixteamhub.cloud/COMPANY
      - https://helixteamhub.cloud/COMPANY/projects/PROJECT (у компании может быть много проектов)
         - https://helixteamhub.cloud/COMPANY/projects/PROJECT/repositories/REPOSITORY (в проекте может быть много репозиториев)
         - https://helixteamhub.cloud/COMPANY/projects/PROJECT/wiki/Home (вики на проект; в корне должен быть каталог *pages*, а в нем страница *Home*)
- JetBrains Space:

# Рейтинги

## Открытость, социальность

1. GitHub
