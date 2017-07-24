#### Проблема:
Периодически при попытке сделать bundle install после добавления нового гема или установить новый гем через консоль, возникает ошибка:  
`cannot open .git/FETCH_HEAD: Permission denied`  
[Полный лог ошибки](https://gist.github.com/Evanto/57a3a0f4abcbc8c94ee5e0bc613d37a9)   
Ее получается избежать ухищрениями: 
1) удалить cache directory `'/home/ubuntu/.bundle/cache/git/shoulda-matchers-e04e9ade87805b3667f97d976fd84556605e66f8'`, как советует лог  
2) установить гем из-под `sudo`  
Пофиксить ее полностью не получается. Попробованы команды, рекомендованные тут: [SO: error: cannot open .git/FETCH_HEAD: Permission denied](https://stackoverflow.com/questions/13195814/trying-to-git-pull-with-error-cannot-open-git-fetch-head-permission-denied)  



Полезные ссылки:   
[SO: error: cannot open .git/FETCH_HEAD: Permission denied](https://stackoverflow.com/questions/13195814/trying-to-git-pull-with-error-cannot-open-git-fetch-head-permission-denied) 