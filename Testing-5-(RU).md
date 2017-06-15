Для методов-предикатов в rspec есть фича использовать их сразу как мэтчеры: ставим метод после .to/to_not, добавляем be_ и убираем вопросительный знак. Поэтому в юнит-тестах модели для проверки авторства вместо такой формы записи:   
```
   it 'should return true if user owns the question' do
      expect(user.author_of?(question)).to eq true
```
пишем так:  
```
expect(user).to be_author_of(question)
```




