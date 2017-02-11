# Ruby란?
##  - 루비 
   >- 객체지향, 편리함과 가독성이 좋다/문법을 확장해주는 메타프로그래밍 기능
   >- 마츠모토 유키히로가 1993년에 창시한 언어,
   >- 스크립트 언어 패밀리 = 인터프리트, 객체지향, 동적 타이핑 시스템 사용
    
### 콘솔에서 루비 사용하기
작은 따옴표 -> 그 안에 있는 내용이 그 자체로 문자열을 구성한다는 뜻이다.
큰 따옴표 -> 그 안에 담긴 내용을 평가(evluate)한다 -> 문자열 치환 (strig substitution)

```ruby
irb(main):005:0> properties = ['object', 'duck', 'productive', 'fun']
=> ["object", "duck", "productive", "fun"]
irb(main):006:0> properties.each {|property| puts "Ruby is #{property}."}
Ruby is object.
Ruby is duck.
Ruby is productive.
Ruby is fun.
=> ["object", "duck", "productive", "fun"]
```

### 프로그래밍 모델
>- 루비는 순수한 객체지향 언어이다. 
> 모든 것이 객체이다. 
> 숫자는 Fixnum class

```
irb(main):001:0> 4
=> 4
irb(main):002:0> 4.class
=> Fixnum
irb(main):003:0> 4+4
=> 8
irb(main):004:0> 4.methods
=> [:to_s, :-@, :+, :-, :*, :/, :div, :%, :modulo, :divmod, :fdiv, :**, :abs, :magnitude, :==, :===, :<=>, :>, :>=, :<, :<=, :~, :&, :|, :^, :[], :<<, :>>,...
```

### 결정
>- 프로그램은 어떤 결정을 내리기 위해 존재한다.
>- 루비는 대부분의 객체지향 언어나 혹은 절차적 언어와 별로 다르지 않다.

```
irb(main):001:0> x = 4
=> 4
irb(main):002:0> x < 5
=> true
irb(main):003:0> x <= 4
=> true
irb(main):004:0> x > 4
=> false
irb(main):005:0> false.class
=> FalseClass
irb(main):006:0> true.class
=> TrueClass
irb(main):007:0>
```

 - 이 true와 false는 그 자체로 일급 객체에 해당한다.
 - 이를 이용해서 조건문을 만들 수 있다.
```
irb(main):001:0> x = 4
=> 4
irb(main):002:0> x < 5
=> true
irb(main):003:0> puts 'This appears to be false.' unless x == 4
=> nil
irb(main):004:0> if x == 4
irb(main):005:1> puts 'This appears to be true'
irb(main):006:1> end
This appears to be true
=> nil
irb(main):007:0> unless x == 4
irb(main):008:1> puts 'This appears to be false'
irb(main):009:1> else
irb(main):010:1* puts 'This appears to be true'
irb(main):011:1> end
This appears to be true
=> nil
irb(main):012:0> puts 'This appears to be true.' if not true
=> nil
irb(main):013:0> puts 'This appears to be true.' if !true
=> nil
```

- not 과 !등이 있지만, unless 를 통해 똑같은 내용을 좀더 잘 표현할 수 있다.
- while과 until도 비슷하다

```
irb(main):001:0> x = 0
=> 0
irb(main):002:0> x = x + 1 while x < 10
=> nil
irb(main):003:0> x
=> 10
irb(main):004:0> x = x - 1 until x == 1
=> nil
irb(main):005:0> x
=> 1
irb(main):006:0> while x < 10
irb(main):007:1> x = x + 1
irb(main):008:1> puts x
irb(main):009:1> end
2
3
4
5
6
7
8
9
10
=> nil
```

- true와 false 대신 값을 사용하는 것도 가능하다.
```
irb(main):001:0> puts 'This appears to be true.' if 1
This appears to be true.
=> nil
irb(main):002:0> puts ' This appears to be true.' if 'random string'
(irb):2: warning: string literal in condition
 This appears to be true.
=> nil
irb(main):003:0> puts ' This appears to be true.' if true
 This appears to be true.
=> nil
irb(main):004:0> puts ' This appears to be true.' if false
=> nil
irb(main):005:0> puts ' This appears to be true.' if f=nil
(irb):5: warning: found = in conditional, should be ==
=> nil
irb(main):006:0> puts ' This appears to be true.' if nil
=> nil
```

- nil과 false를 제외한 다른 모든 것은 true로 평가된다.