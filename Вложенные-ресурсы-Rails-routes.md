## Rails Nested Routes (Вложенные ресурсы)  

Ссылки:   
[Rails Routing from the Outside In](http://guides.rubyonrails.org/routing.html) ctrl+f 'nested' --> 2.7 Nested Resources  
[Rusrails: Роутинг в Rails](http://rusrails.ru/rails-routing) ctrl+f 'вложенные' -->   2.7. Вложенные ресурсы   
[Всё, что нужно знать о routes, params и формах в Rails](https://mkdev.me/posts/vsyo-chto-nuzhno-znat-o-routes-params-i-formah-v-rails)  

* Вложенные ресурсы надо использовать, когда надо вывести ресурсы объекта (одного или нескольких), принадлежащего родителю.   

## Shallow Nesting  

* Использование опции shallow:
```
# config/routes.rb
resources :semesters, shallow: true do
  resources :courses
end
```
[Rails 5.1.1 ActionDispatch::Routing::Mapper::Resources](http://api.rubyonrails.org/classes/ActionDispatch/Routing/Mapper/Resources.html) ctrl+f 'shallow'  
[Вложенный route вида /:id/:id без указания моделей](http://connect.thinknetica.com/t/vlozhennyj-route-vida-id-id-bez-ukazaniya-modelej/58)  
