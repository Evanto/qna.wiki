Questions:
1. How `dependent: :destroy` is used?
1. How to detect when to link to model tables via foreign key or an id (and what to use when)? Commands to do it?
1. How do I view my Postgres DB? (both in console and with viewer)?
1. What and why should I add to `spec/factories/answers.rb` in module 3 task (FactoryGirl)? 
A:
Initials contents of the file:
```
FactoryGirl.define do
  factory :answer do
    body "MyText"
  end
end
```
It should be:
```
FactoryGirl.define do
  factory :answer do
    body "Test answer"
    association :question, factory: :question
  end
end
```
For explanation see: [Factory Girl Associations](http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md#Associations)  
Example found in: [Dmitry Kolobaev's repo](https://github.com/diko4096/lrn1/blob/feature/questions/spec/factories/answers.rb)  
[Discussion](http://connect.thinknetica.com/t/rustam-ahmetov-rustamakhmetov/4472/12)  
Прогнать тест answer: `rspec spec/models/answer_spec.rb`  
Чтобы запустить 1 конкретный тест (спеку), а не весь файл, после названия теста через двоеточие указать номер строки `it 'test' do` спеки, которую хотите запустить: `rspec spec/models/answer_spec.rb:10`    
Run all tests with 1 command: `bundle exec rspec`    
[SO: RSpec - Is there a way to run all tests with one command?](http://stackoverflow.com/questions/7203941/rspec-is-there-a-way-to-run-all-tests-with-one-command)  
[SO: RSspec how to run a single test?](http://stackoverflow.com/questions/6116668/rspec-how-to-run-a-single-test?rq=1)  



1. `dependent: :destroy` отвечает за автоматическое удаление связанных моделей.  
Postgres DB viewer: check out Valentina Studio, [phpPgAdmi](http://phppgadmin.sourceforge.net/doku.php)  
linking db tables: you can link with question_id or ..  
Findings:  
1. Созданные в postgresql базы данных не будут находится в папке db. Чтобы узнать список БД:
`psql -U [имя учетной записи Linux] -l
1. to push a brunch with just `git push` in future, do:  
`git push --set-upstream origin Vetka_1`  
1. Фикстуры - это тестовые данные (данные для тестирования)
1. What is Factory Girl? [Youtube](https://www.youtube.com/watch?v=YJToTitQRLU)
[Научись Rails: Factory Girl](https://www.youtube.com/watch?v=gDThzVken74)
 

