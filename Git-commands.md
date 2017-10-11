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
[Rolling git merge back to normal](https://torbjornzetterlund.com/rolling-git-merge-back-normal/)
10. ` git branch --contains <shakey>`
найти, в каких ветках есть такой коммит по его номеру
[How to list branches that contain a given commit?](https://stackoverflow.com/questions/1419623/how-to-list-branches-that-contain-a-given-commit)
11. `git commit --amend` - изменение (редактирование, дополнение) последнего коммита. Если вы ошиблись в последнем коммите, перезапишите его этой командой. Сначала добавьте последние изменения с помощью `git add .`, затем закоммитьте их с параметром `--amend`, сделав `git commit --amend`. Исправления добавятся в ваш последний коммит. Если вы хотите изменить название последнего коммита, используйте `git commit --amend -m "новое название"`. Ошибочный коммит будет удален, а новый сохранен вместо него.  