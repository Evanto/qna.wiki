[factory_girl GETTING_STARTED](http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md)
[factory_girl Associations](http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md#Associations)
Installation: add `factory_girl_rails` gem to your Gemfile:
```
group :development, :test do
  gem 'factory_girl_rails'
end
```

После добавления гема в папке spec появится папка factories (фабрики): spec/factories. Внутри будут файлы фабрик каждой модели. В этих файлах, в блоке do мы перечисляем все атрибуты, которые хотим определить для каждой вновь создаваемой модели. Например, для модели User для каждого юзера мы хотим иметь атрибуты login, email. В нашем случае мы хотим, чтобы каждый answer создавался с атрибутом question id - то есть, чтобы каждый ответ при создании имел id вопроса.


У каждой фабрики есть имя и набор атрибутов. Надо делать 1 фабрику на каждый класс, указывая простейший набор атрибутов, необходимых для создания экземпляра класса.  https://github.com/thoughtbot/factory_girl/blob/master/GETTING_STARTED.md

У фабрик тоже бывают связи: 
http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md#Associations
См associations for belongs_to

Как в фабрике прописать, чтобы каждый answer создавался с атрибутом соответствующего вопроса?  


## factory_girl associations