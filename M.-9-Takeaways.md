1. `exists?` - проверка существования объекта (записи) в бд     
При создании голосовалки проверить, голосовал ли уже юзер за этот объект, можно методом `exists?`, например:  
```
def has_vote_by?(user)
  self.votes.exists?(user_id: user.id)
end
```  
`exists?` - один из проверочных методов ActiveRecord, который проверяет, существует ли объект в бд, возвращает `true` или `false`.    
Links: 
* [Существование объектов](http://v32.rusrails.ru/active-record-query-interface/existence-of-objects)
* [Запросы Active Record](http://codenamecrud.ru/ruby-on-rails/active-record-queries)
* [empty?, blank?, any?, exists? methods of Ruby on Rails ActiveRecord](https://andreigridnev.com/empty-blank-any-exists-methods-of-ruby-on-rails-activerecord/)

2.
`.reload` ensures that an object has latest data that is currently stored in database (reloads the attributes of an object (like @question) from the db.    
There are times when the in-memory state of an object may be out of sync with it's corresponding values in the database. When this happens, you must call `.reload` on the in-memory object in order to refresh the values from the db. It is important to understand In-memory vs Database. Whenever a query is executed, it loads the relevant data from the database into memory.  
Links:   
* [In-Memory vs. Database Layer -- .reload](http://www.derrick-mar.com/rails_blog/under_the_hood_posts/ar_reload)
* [Why use 'reload' method after saving object?](https://stackoverflow.com/questions/22259641/why-use-reload-method-after-saving-object-hartl-rails-tut-6-30)

3. 
как суммировать голоса в числовой колонке value:
```
  def rating
    votes.sum(:value)
end
```

4. `controller_name.classify.constantize`

Links:
* [How to get the model class name based on the controller class name?](https://stackoverflow.com/questions/4869917/rails-how-to-get-the-model-class-name-based-on-the-controller-class-name)
* [controller_name classify constantize model_name ](http://www.blogs8.cn/posts/EsGfe82)  