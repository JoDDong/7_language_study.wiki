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
- 논리적 연산자의 경우, 소수의 예외를 제외하면 다른 언어와 비슷하다.
- and (&&)은 논리적으로 and를 의미한다.
- or(||)은 논리적으로 or이다.
- 논리 연산자의 경우 인터프리터는 계산 결과가 명확하게 결정될 때까지만 계산을 수행한다. 표현 전체를 계산하고 싶으면, & 혹은 | 연산자를 사용해라.
```
irb(main):001:0> true and false
=> false
irb(main):002:0> true or false=> true
SyntaxError: (irb):2: syntax error, unexpected tASSOC, expecting $end
true or false=> true
               ^
        from /usr/bin/irb:12:in `<main>'
irb(main):003:0> false && false
=> false
irb(main):004:0> true && this_will_cause_an_error
NameError: undefined local variable or method `this_will_cause_an_error' for main:Object
        from (irb):4
        from /usr/bin/irb:12:in `<main>'
irb(main):005:0> false && this_will_not+cause+anerror
=> false
irb(main):006:0> true or this_will_not_cause_an_error
=> true
irb(main):007:0> true | this_will_cause_an_error
NameError: undefined local variable or method `this_will_cause_an_error' for main:Object
        from (irb):7
        from /usr/bin/irb:12:in `<main>'
irb(main):008:0> true | false
=> true
```

- 실제 프로그래밍에서는 결과가 나오면 테스트를 중단하는 단축평가(short-circuit) 연산자 (&&나 ||)를 사용해라.

### 오리 타이핑 (duck typing)
>- 강한 타이핑을 사용하는 언어는 특정한 연산이 일어날 때, 그러한 연산이 어떤 오류를 만들어내기 전에 자료형을 검사한다.
>이러한 검사는 인터프리터, 컴파일러, 혹은 실행 ㅣ간에 일어날 수 있다.
```
irb(main):001:0> 4 + 'four'
TypeError: String can't be coerced into Fixnum
        from (irb):1:in `+'
        from (irb):1
        from /usr/bin/irb:12:in `<main>'
irb(main):002:0> 4.class
=> Fixnum
irb(main):003:0> (4.0).class
=> Float
irb(main):004:0> 4 + 4.0
=> 8.0
```
- 루비는 강한 타이핑을 사용한다. 
 -> 자료형이 서로 충돌을 일으키면 에러가 발생한다는 뜻.
 -> 형 검사를 컴파일이 아니라 실행 시간에 수행한다.
 -- 함수를 일반적인 경우보다 미리 정의할때는?

```
irb(main):001:0> def add_them_up
irb(main):002:1> 4 + 'four'
irb(main):003:1> end
=> nil
irb(main):004:0> add_them_up
TypeError: String can't be coerced into Fixnum
        from (irb):2:in `+'
        from (irb):2:in `add_them_up'
        from (irb):4
        from /usr/bin/irb:12:in `<main>'
```

- 코드를 실제로 실행하기 전까지는 형 검사를 수행하지 않는다 -> 동적 타이핑
- 정적 타이핑을 사용하는 경우,  컴파일러나 여러 도구가 에러를 잡아낼 수 있다.
- 동적 타이핑 시스템에서는 그런 도움을 받을 수 없다.
- But, 잠재적인 장점도 가지고 있다.
	- 1. 클래스가 서로 동일한 방식으로 행동하기 위해서 똑가은 부모로부터 상속할 필요가 없다.
```
irb(main):001:0> i = 0
=> 0
irb(main):002:0> a = ['100', 100.0]
=> ["100", 100.0]
irb(main):003:0> while i < 2
irb(main):004:1> puts a[i].to_i
irb(main):005:1> i = i + 1
irb(main):006:1> end
100
100
=> nil
```
	
 - 오리 타이핑
	 - 배열의 첫 번째 요소는 String이고, 두 번째는 Float이다.
	 - 동일 코드가 두 요소를 to_i라는 메서드를 통해 정수로 바꾼다.
		 - 실제로 주어진 자료형이 무엇인지 신경 쓰지 않는다.
		 - 그게 오리처럼 걷고, 꽥꽥거리면 오리다.
	 - 오리 타이핑은 깔끔한 객체지향 설계에서 중요함
		 - 객체지향의 설계 철학은 구체적인 구현이 아니라 인터페이스를 대상으로 코드를 작성해야 하는것.
		 - 오리 타이핑을 사용해 불필요한 코드를 이용하지 않아도 이와 같은 철학을 따르기가 매우 쉽다.
			 - 어떤 객체가 push, pop 메서드를 가지고 있으면, 우린 객체의 자료형과 관계없이 이걸 스택으로 취급할 수 있다. 이 메서드가 없으면 스택이 아니다.
			 

##### 1일차 문제
- "Hello, world"문자열을 출력하라.
```
irb(main):014:0> puts 'hello, world'
hello, world
```
- "Hello, Ruby"라는 문자열에서 "Ruby"라는 단어의 인덱스를 찾아보라.
```
irb(main):015:0> "Hello, Ruby".index('Ruby')
=> 7
```
- 당신 자신의 이름을 열 번 출력해라.
```
irb(main):017:0> while x < 10
irb(main):018:1> x = x + 1
irb(main):019:1> puts 'Lim SuJeong'
irb(main):020:1> end
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
Lim SuJeong
```
- 1부터 10까지의 숫자를 대상으로 "This is sentence number 1"이라는 문자열을 출력하라.
```
irb(main):022:0> number = (1..10).to_a
=> [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
irb(main):024:0> number.each {|num| puts "This is sentence number #{num}."}
This is sentence number 1.
This is sentence number 2.
This is sentence number 3.
This is sentence number 4.
This is sentence number 5.
This is sentence number 6.
This is sentence number 7.
This is sentence number 8.
This is sentence number 9.
This is sentence number 10.
=> [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```
