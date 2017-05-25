Ссылки:   
[Rails Routing from the Outside In](http://guides.rubyonrails.org/routing.html) Ctrl+f 'nested' --> 2.7 Nested Resources  
[Rusrails: Роутинг в Rails](http://rusrails.ru/rails-routing) Ctrl+f 'вложенные' -->   2.7. Вложенные ресурсы   
[Всё, что нужно знать о routes, params и формах в Rails](https://mkdev.me/posts/vsyo-chto-nuzhno-znat-o-routes-params-i-formah-v-rails)  

* Вложенные ресурсы надо использовать, когда надо вывести ресурсы объекта (одного или нескольких), принадлежащего родителю.   
* Использование опции shallow:
```
# config/routes.rb
resources :semesters, shallow: true do
  resources :courses
end
```