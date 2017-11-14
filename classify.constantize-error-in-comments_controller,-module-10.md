При добавлении комментария через форму, в терминале возникает ошибка:
```
NameError (wrong constant name ):
  
app/controllers/comments_controller.rb:17:in `load_commentable'
```
Не загружает `commentable` (Question или Answer).
Проверим колонки таблицы комментариев:
```
ubuntu@rails-dev-box:~/www/qna$ rails c
irb(main):001:0> Comment.column_names
=> ["id", "user_id", "body", "commentable_type", "commentable_id", "created_at", "updated_at"]
```