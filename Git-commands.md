1. `git branch`
просмотреть список всех веток в текущем репозитории
2. `git branch -a`
то же, включая удаленные (remote) ветки
3. `git checkout -b <имя-новой-ветки>`
создать новую ветку, указывающую на текущий HEAD, и переключиться на нее
4. `git branch -d <имя-ветки>`
удалить ветку
5. `man git-команда`, например: `man git-cherry-pick`
посмотреть мануал git по команде
6. `git checkout <имя-ветки>`
переключиться на ветку
7. `git diff`
shows the difference between the working directory and the staging area
8. `git checkout -- *`
удалить все незакомиченные изменения (откатиться в начало коммита, на момент последнего состояния прошлого коммита)
9. `git reset --merge`
откатить неудавшися merge