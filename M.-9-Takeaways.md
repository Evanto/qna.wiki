1. `exists?` - проверка существования объекта     
При создании голосовалки проверить, голосовал ли уже юзер за этот объект, можно методом `exists?`, например:  
`self.votes.exists?(user_id: current_user.id)`   
`exists?` - один из проверочных методов ActiveRecord, который проверяет, существует ли объект в бд, возвращает `true` или `false`.    
Links: 
* [Существование объектов](http://v32.rusrails.ru/active-record-query-interface/existence-of-objects)
* [Запросы Active Record](http://codenamecrud.ru/ruby-on-rails/active-record-queries)
* [empty?, blank?, any?, exists? methods of Ruby on Rails ActiveRecord](https://andreigridnev.com/empty-blank-any-exists-methods-of-ruby-on-rails-activerecord/)