1. `exists?` - проверка существования объекта     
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