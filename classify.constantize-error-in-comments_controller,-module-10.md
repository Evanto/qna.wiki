При добавлении комментария через форму, в терминале возникает ошибка:
```
NameError (wrong constant name ):
  
app/controllers/comments_controller.rb:17:in `load_commentable'
```
если в rb:17:
```
@commentable = (params[:comment][:commentable_type]).constantize.find(params[:comment][:commentable_id])
```
и 
```
NameError (undefined local variable or method `commentable_type' for #<CommentsController:0x007fbac6eadde0>):
  
app/controllers/comments_controller.rb:18:in `load_commentable'
```
если в rb:18:
```
@commentable = commentable_type.classify.constantize.find(params[:commentable_id])
```
Не загружает `commentable` (Question или Answer).
Проверим колонки таблицы комментариев:
```
ubuntu@rails-dev-box:~/www/qna$ rails c
irb(main):001:0> Comment.column_names
=> ["id", "user_id", "body", "commentable_type", "commentable_id", "created_at", "updated_at"]
```