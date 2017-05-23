Проблема:
1. После написания тестов для экшена show спека 2 валится с нестандартной ошибкой:
```
 2) QuestionsController GET #show render show view
     Failure/Error: expect(response).to render_template(:show)
       expecting <"show"> but rendering with <[]>

```
2. Стало вылезать предупреждение о, как я полгалаю, конфликте глобальных и локальных гемов:
```
WARN: Unresolved specs during Gem::Specification.reset:
      minitest (~> 5.1)
WARN: Clearing out unresolved specs.

```



```
require 'rails_helper'

RSpec.describe QuestionsController, type: :controller do
  describe 'GET #index' do
    let(:questions) { create_list(:question, 2) } # синтаксис RSpec

    before do
      get :index # вызываем метод index контроллера
    end

    it 'populates an array of all questions' do
      expect(assigns(:questions)).to match_array(questions)
   end

    it 'renders index view' do
      expect(response).to render_template :index
    end
  end

  describe 'GET #show' do
    let(:question) { create(:question) }

    it 'assigns the requested question to @question' do
      get :show, params: { id: @question }
      expect(assigns(:question)).to eq question
    end

    it 'renders show view' do
      expect(response).to render_template :show
    end
  end
end

```
Указанные ошибки в консоли после запуска тестов:
```
ubuntu@rails-dev-box:~/www/qna$ rspec spec/controllers/questions_controller_spec.rb 
WARN: Unresolved specs during Gem::Specification.reset:
      minitest (~> 5.1)
      nokogiri (>= 1.5.9, >= 1.6)
      builder (~> 3.1)
      rake (>= 0.8.7)
      thor (< 2.0, >= 0.18.1)
WARN: Clearing out unresolved specs.
Please report a bug if this causes problems.
DEPRECATION WARNING: ActiveSupport.halt_callback_chains_on_return_false= is deprecated and will be removed in Rails 5.2. (called from <top (required)> at /home/ubuntu/www/qna/config/initializers/new_framework_defaults.rb:23)
..FF

Failures:

  1) QuestionsController GET #show assigns the requested question to @question
     Failure/Error: get :show, params: { id: @question }
     
     ActionController::UrlGenerationError:
       No route matches {:action=>"show", :controller=>"questions", :id=>nil}
     # /var/lib/gems/2.4.0/gems/rails-controller-testing-1.0.2/lib/rails/controller/testing/template_assertions.rb:61:in `process'
     # /var/lib/gems/2.4.0/gems/rails-controller-testing-1.0.2/lib/rails/controller/testing/integration.rb:12:in `block (2 levels) in <module:Integration>'
     # ./spec/controllers/questions_controller_spec.rb:24:in `block (3 levels) in <top (required)>'

  2) QuestionsController GET #show render show view
     Failure/Error: expect(response).to render_template(:show)
       expecting <"show"> but rendering with <[]>
     # ./spec/controllers/questions_controller_spec.rb:29:in `block (3 levels) in <top (required)>'

Finished in 0.13143 seconds (files took 3.16 seconds to load)
4 examples, 2 failures

Failed examples:

rspec ./spec/controllers/questions_controller_spec.rb:23 # QuestionsController GET #show assigns the requested question to @question
rspec ./spec/controllers/questions_controller_spec.rb:28 # QuestionsController GET #show render show view
```

UPD
проблема 1 пофиксилась, причина - забыла удалить `config.include FactoryGirl::Syntax::Methods` в `spec_helper.rb` при переносе в `rails_helper.rb`.

asked here:
[forum branch for task 4](https://github.com/Evanto/qna/wiki/expecting--%22show%22--but-rendering-with--%5B%5D)
