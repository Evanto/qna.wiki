#### Проблема:
Периодически при `bundle install` после добавления нового гема или установке гема через консоль, возникает ошибка:  
`cannot open .git/FETCH_HEAD: Permission denied`  
[Полный лог ошибки](https://gist.github.com/Evanto/57a3a0f4abcbc8c94ee5e0bc613d37a9)   
Ее получается избежать ухищрениями: 
1) Удалить cache directory `'/home/ubuntu/.bundle/cache/git/shoulda-matchers-e04e9ade87805b3667f97d976fd84556605e66f8'`, как советует лог  
2) Установить гем из-под `sudo`  
Пофиксить ее полностью не получается. Попробованы команды, рекомендованные тут: [SO: error: cannot open .git/FETCH_HEAD: Permission denied](https://stackoverflow.com/questions/13195814/trying-to-git-pull-with-error-cannot-open-git-fetch-head-permission-denied)  

По-видимому, проблема в этом:  
For whatever reason, you do not have access to the local file `.git/FETCH_HEAD`  

Полезные ссылки:   
[SO: error: cannot open .git/FETCH_HEAD: Permission denied](https://stackoverflow.com/questions/13195814/trying-to-git-pull-with-error-cannot-open-git-fetch-head-permission-denied)   
[SO: same problem](https://superuser.com/questions/334055/git-pulling-without-root-access)  