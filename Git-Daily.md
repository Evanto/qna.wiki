### 1. Как временно переключиться в один из прошлых коммитов чтобы посмотреть содержимое?   
```
master branch:
                
                i   wt
A - B - C - D - ? - ?
            ↑
           HEAD
          
```
`A`, `B`, `C`, `D` — коммиты в ветке master.
`HEAD` — положение указателя HEAD.
`i`    — индекс Git. Если совпадает c `HEAD` - пуст. Если нет - содержит изменения, подготовленные к следующему коммиту.
`wt`   — состояние рабочей области проекта (working tree). Если совпадает с `i` — нет неиндексированных изменений, если не совпадает — есть изменения.
↑      — коммит, на который указывает `HEAD`.


##### 1. Временно переключиться на другой коммит 

Перейти в коммит `aaaaa`:    
`git checkout aaaaa`   
, где `aaaaa` - ключ коммита из лога команды `git log`.  
Пример отображения коммита в логе:  
```
commit e75e50de3fd1afccae9debcc4e71c01b5954a386
Author: Ivan Ivanich <test@gmail.com>
Date:   Wed Sep 6 18:29:41 2017 +0300

    voting works ok for questions, but not for answers
```
После этого репозиторий будет находиться в состоянии «detached HEAD»:

```
eva@eva-CR70-2M-CX70-2OC-CX70-2OD:~/Develop/Ruby/qna$ git checkout e75e50de3fd1afccae9debcc4e71c01b5954a386
Note: checking out 'e75e50de3fd1afccae9debcc4e71c01b5954a386'.

You are in the 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b <new-branch-name>

HEAD is now at e75e50d... voting works ok for questions, but not for answers
```

 Чтобы переключиться обратно, используйте имя ветки (например, master):

`git checkout master`  

Ещё по теме:   
[Как вернуться (откатиться) к более раннему коммиту?](https://ru.stackoverflow.com/questions/431520/%D0%9A%D0%B0%D0%BA-%D0%B2%D0%B5%D1%80%D0%BD%D1%83%D1%82%D1%8C%D1%81%D1%8F-%D0%BE%D1%82%D0%BA%D0%B0%D1%82%D0%B8%D1%82%D1%8C%D1%81%D1%8F-%D0%BA-%D0%B1%D0%BE%D0%BB%D0%B5%D0%B5-%D1%80%D0%B0%D0%BD%D0%BD%D0%B5%D0%BC%D1%83-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D1%83)    

Ниже про черрипик неверно написано, поправить потом. 

### 2. Как переместить несколько выбранных коммитов в другую ветку? 
Cherry-Pick – способ забрать в текущую выбранную ветку отдельный коммит из другой ветки, не затрагивая остальных коммитов.  Полезен, когда есть ветка на удаление, но в ней есть нужные коммиты, которые надо перенести.

`git cherry-pick` позволяет переносить несколько коммитов сразу. Для этого нужно задать, например, диапазон коммитов: `git cherry-pick F..E`. [Подробнее о задании диапазонов коммитов (en)](https://git-scm.com/docs/gitrevisions.html)

Справка по команде:
`man git-cherry-pick`

Как черрипикнуть коммит `X` из ветки `A` в ветку `B`?
1) Переключиться на ветку, ИЗ которой переносим коммит: `git checkout A` 
2) Получить хэш коммита, который хотим черрипикнуть, из лога: `git log`
3) Черрипиком перейти в ветку, куда переносим коммит: `git checkout cherry-pick`
4) Черрипичим в нее коммит: `git cherry-pick X`, `X` - хэш коммита `X`.  

Links:
- [Как перетащить несколько коммитов в другую ветку в git?](https://ru.stackoverflow.com/questions/318251/%D0%9A%D0%B0%D0%BA-%D0%BF%D0%B5%D1%80%D0%B5%D1%82%D0%B0%D1%89%D0%B8%D1%82%D1%8C-%D0%BD%D0%B5%D1%81%D0%BA%D0%BE%D0%BB%D1%8C%D0%BA%D0%BE-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%BE%D0%B2-%D0%B2-%D0%B4%D1%80%D1%83%D0%B3%D1%83%D1%8E-%D0%B2%D0%B5%D1%82%D0%BA%D1%83-%D0%B2-git)
- [Cherry Picking a Range of Commits with Git](https://www.tollmanz.com/git-cherry-pick-range/)
- [git-cherry-pick Manual Page](https://www.kernel.org/pub/software/scm/git/docs/git-cherry-pick.html) 
- [Cherry Picking - Small Git lesson ](https://swsblog.stanford.edu/blog/cherry-picking-small-git-lesson)
