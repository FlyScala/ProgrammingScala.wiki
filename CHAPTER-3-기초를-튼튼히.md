> 박새미(1, 2, 3) 박창규(4, 5) 서인혁(6, 7) 우명인(8, 9, 10) 이정훈(11, 12) 이현희(13, 14, 15)


# 3 기초를 튼튼히
## 3.1 연산자 오버로딩?
* `1 + 2`는 `1.+(2)`와 같다. 
* 거의 모든 문자를 식별자(identifier)로 사용 할 수 있다.
```scala
val xyz_++= = 1 // 정상적으로 컴파일 됨
val xyz++= = 1 // 컴파일 되지 않음
```
* `val abc_+~!@#%^&:<>?*= = 1` 같은 형태도 가능
* `_` 뒤에서는 연산자와 문자를 섞어 쓸 수 없음.
* 연산자로 시작하면 나머지 문자도 모두 연산자가 되어야 함. 즉 `val ++- = 3`은 가능하지만 `val ++a = 3`는 불가능
* ``` ` ``` 으로 묶어서, 띄어쓰기등을 제약 없이 식별자로 사용 할 수 있다.
``` `test that addition works` = assert(1 + 1 == 2) ```
* 패턴매칭 식별자, 소문자는 새로 할당되는 변수, 대문자는 타입으로 인식한다.
```scala
def foo(str: String) = {
    val word = "bar" 
    str match {
      case word => println(word)
      case _    => println("Something else")
    }
  } 
```
```scala
def foo(str: String) = {
    val Word = "bar" 
    str match {
      case Word => println(word) // 컴파일 오류, 대문자이므로 타입으로 인식함
      case _    => println("Something else")
    }
  } 
```
> 이런 제약은 Erlang에서 왔다고 한다(?)

### 3.1.1 편의 구문
연산자는 반드시 필요한 경우에만 사용하도록 한다.

## 3.2 빈 인자 목록이 있는 메서드 
* `"hello".length()``` 처럼 원래 `()`가 존재하는 경우는 생략 가능, `List.size`처럼 원래 존재하지 않는 경우 `()`를 붙이면 오류가 발생함.
* 스칼라의 관례는 부수효과(side effect)가 존재하는 경우는 `()`를 붙여준다.
```scala
List(1, 2, 3, 4).filter((i: Int) => isEven(i)).foreach((i: Int) => println(i)) List(1, 2, 3, 4).filter(i => isEven(i)).foreach(i => println(i))
List(1, 2, 3, 4).filter(isEven).foreach(println)
List(1, 2, 3, 4) filter isEven foreach println
```

## 3.3 우선순위 규칙
* 연산자는 일반적인 연산 순서와 거의 같다.
* 단, `::`, `+:` 처럼 마지막에 `:`이 오는 경우는 우측결합이 된다.
```scala
1 :: 2 :: 3 :: List()        //> List(1, 2, 3)
List().::(3).::(2).::(1)     //> List(1, 2, 3)
```

## 3.4 영역 특화 언어 
* 내장 DSL의 예로 ScalaTest
* 스칼라의 기존 XML, [Json4s](http://json4s.org/)에서 Json 예제를 참고 

## 3.5 스칼라 if 문 
* 항상 값을 리턴함
* 리턴 타입은 최소 상위 바운드
```scala
if(true) List(1) else Set(1) //> Iterable[Int]
```

## 3.6 스칼라 for 내장
* for comprehension (for 내장), for expression (for 식) 으로 부름. 
* 내장 = 보통 하나 이상의 컬렉션을 순회하면서, 해당 컬렉션을 이해하고 새로운 컬렉션을 계산

### 3.6.1 for 루프 
* 아무 값도 반환하지 않으며, 부수효과만을 사용하는 경우
```scala
val dogBreeds = List("Doberman", "Yorkshire Terrier", "Dachshund", "Scottish Terrier", "Great Dane", "Portuguese Water Dog")

for (breed <- dogBreeds)
  println(breed)
```
~~~
Doberman
Yorkshire Terrier
Dachshund
Scottish Terrier
Great Dane
Portuguese Water Dog
~~~

### 3.6.2 제너레이터 식
 * 3.6.1의 코드에서 'breed <- dogBreeds'와 같은 부분을 제터레이터 식이라고 함
 * ___제너레이터 식 : 컬렉션으로부터 개별 값을 생성___
```scala
for(i <- 1 to 10) println(i)
```
~~~
1
2
3
4
5
6
7
8
9
10
~~~

### 3.6.3 가드: 값 걸러내기
 * for 내장에 if문을 추가하여 원하는 원소만을 남겨두고 값을 걸러냄
 * 가드는 하나 뿐 아니라 둘 이상도 사용 가능함
```scala
// 하나의 가드 사용
val dogBreeds = List("Doberman", "Yorkshire Terrier", "Dachshund", "Scottish Terrier", "Great Dane", "Portuguese Water Dog")

for (breed <- dogBreeds
  if breed.contains("Terrier")
  if !breed.startsWith("Yorkshire")
  // if breed.contains("Terrier") && !breed.startsWith("Yorkshire")
)
    println(breed)
```
~~~
// Terrier라는 문자열을 포함하며, Yorkshire로 시작하지 않는 원소만을 남겨둠
Scottish Terrier
~~~

### 3.6.4 yield로 값 만들어내기
 * yield 키워드를 이용해서 for 식에서 새로운 컬렉션을 만듬
```scala
val dogBreeds = List("Doberman", "Yorkshire Terrier", "Dachshund", "Scottish Terrier", "Great Dane", "Portuguese Water Dog")

val filteredBreeds = for {
  breed <- dogBreeds
  if breed.contains("Terrier") && !breed.startsWith("Yorkshire")
} yield breed

println(filteredBreeds)
```
~~~
List(Scottish Terrier)
~~~
 * for 식을 반복하면서 걸러낸 결과를 breed라는 이름의 값으로 만들어내고, 매번 누적됨
 * 결과컬렉션은 최종적으로 filteredBreeds에 저장됨
 * ___결과컬렉션의 타입은 for 식의 대상 컬렉션의 타입으로부터 추론됨___

### 3.6.5 확장 영역과 값 정의
 * 스칼라의 for 내장은 for 식의 앞부분에서 정의한 값을 뒷부분에서 참조할 수 있음
```scalc
val dogBreeds = List("Doberman", "Yorkshire Terrier", "Dachshund", "Scottish Terrier", "Great Dane", "Portuguese Water Dog")

for {
 breed <- dogBreeds
 upcaseBreed = breed.toUpperCase()
} println(upcaseBreed)
```
~~~
DOBERMAN
YORKSHIRE TERRIER
DACHSHUND
SCOTTISH TERRIER
GREAT DANE
PORTUGUESE WATER DOG
~~~
 * for식의 앞부분에서 정의한 breed를 그 다음 식에서 사용해서 대문자로 변환함

```scala
  val dogBreeds = List(Some("Doberman"), None, Some("Yorkshire Terrier"),
                        Some("Dachshund"), None, Some("Scottish Terrier"),
                        None, Some("Great Dane"), Some("Portuguese Water Dog"))

  println("first pass : ")
  for {
    breedOption <- dogBreeds
    breed <- breedOption
    upcaseBreed = breed.toUpperCase()
  } println(upcaseBreed)

  println("second pass : ")
  for {
    Some(breed) <- dogBreeds
    upcaseBreed = breed.toUpperCase()
  } println(upcaseBreed)
```
 * for식 안의 upcaseBreed는 변경불가능한(immutable) 값이지만 val 키워드를 붙여줄 필요는 없음
 * Option(Some, None) 기반의 컬렉션을 사용
 * None으로부터 객체를 뽑아내면 원래 예외가 발생하지만, for 내장은 알아서 None 처리를 건너뜀 ('if breedOption != None'을 명시적으로 추가한 것과 같은 효과)
 * ___for 내장의 첫번째 식은 반드시 화살표를 사용한 추출,반복을 수행해야 함___
 * 스칼라에는 일반적인 언어에서 사용하는 break, continue 기능을 지원하지 않음 -> 조건식이나 재귀 사용, 컬렉션에서 미리 filtering 수행

## 3.7 다른 루프 표현 
 * for 내장이 강력하고 유연한 기능을 지원해 다른 루프는 거의 사용하지 않음

### 3.7.1 스칼라 while 루프
 * 조건이 참인 동안 코드 블록 반복

### 3.7.2 스칼라 do-while 루프
 * while과 마찬가지로 조건이 참인 동안 코드 블록 반복
 * while과 다르게 블록을 먼저 실행한 다음에 조건을 만족하는지 검사

## 3.8 조건 연산자
* `&&`, `||`, `>`, `>=`

## 3.9 try, catch, finally 사용하기 
* finally 는 리턴 값, 타입추론에 영향을 미치지 않음. (책에 없는 듯?)
```scala
val result: String = try {
  throw new RuntimeException()
  "Foo"
} catch {
  case e: RuntimeException => "Bar" // 패턴매칭을 사용 할 수 있음.
} finally {
  "FooBar"  // 리턴 되지 않음.
}
```

## 3.10 이름에 의한 호출과 값에 의한 호출
* Call by name
* 스칼라 덕 타이핑?

## 3.11 지연값 
* 메소드 호출과 비슷 그러나 딱 한 번만 수행 
* lazy 키워드 사용 
* 지연값을 마구 사용하는 것은 비효율적, 꼭 필요한 부분에서만 사용 

```scala 
object ExpensiveResource {
  lazy val resource: Int = init() 
  def init(): Int = {
      // 시간이 오래 걸리는 작업 수행  
      0 
  }
}
```

## 3.12 열거값 
* Scala에서는  열거값이 기본 구성 요소가 아님 
* Enumeration 클래스를 확장한 객체를 사용 

* 예제 
```scala
object Breed extends Enumeration {
  type Breed = Value
  val doberman = Value("Doberman Pinscher")
  val yorkie = Value("Yorkshire Terrier")
  val scottie = Value("Scottish Terrier")
  val dane = Value("Great Dane")
  val portie = Value("Protuguese Water Dog")
}

println("ID\tBreed")
for (breed <- Breed.values)
  println(s"${breed.id}\t$breed")

println("\nJust Terrier:")
Breed.values.
  filter(_.toString.endsWith("Terrier")).
  foreach(println)
```
~~~
ID    Breed
0     Doberman Pinscher
1     Yorkshire Terrier
2     Scottish Terrier 
3     Grate Dane 
4     Portuguese Water Dog 

Just Terrier: 
Yorkshire Terrier
Scottish Terrier 
~~~

* 열거값에 굳이 이름을 붙일 필요가 없는 경우 
```scala
object WeekDay extends Enumeration {
  type WeekDay = Value 
  val Mon, Tue, Wed, Thu, Fri, Sat, Sun = Value 
} 
```

## 3.13 문자열 인터폴레이션 

* 문자열 인터폴레이선(interpolation) - 스칼라 2.10 부터 도입된 특징으로 중간에 빠져 있는 있던 정보를 채워 넣음

* 단순한 변수참조 - 중괄호 생략
```scala
val name = "Buck Trends"
println(s"Hello, $name")
```

* 달러 기호 $자체를 표시하려면 $$
```scala
println("$") // $출력
println(s"$")  // s를 붙이면 $는 인터폴레이선 처리를 위해 에러가 발생
println(s"$$")  // $를 사용하기 위해서는 $$를 사용해야한다.
```

* 문자열 인터폴레이션의 두가지 유형
* ___printf와 같은 형식화를 지원___
- println 을 printf 형식화로 사용하기 위해 자바의 Formtter(http://bit.ly/1wl7yOL) 를 사용한다.
- 문자열 앞에 f를 붙이고 printf 형식 문자열을 덧붙여야 한다.
```scala
println(f"$number%.4f")
```
- 사용한 변수의 타입과 형식 지정이 일치해야 한다. 
```scala
val d = 100.22
f"${d}%2d"
```
- 하지만 일부는 암시적 변환이 적용되기도 한다.
```scala
val i = 200
f"${i}%.2f"
```
* ___Raw문자열 인터폴레이션 - \n과 같은 이스케이프 문자를 변환하지 않는다.___
```scala
raw"123\n$name\n456"
```

* 여전히 자바의 String.format(http://bit.ly/1wl7Bdg) 정적 메서드를 사용해서 printf와 비슷한 형식화를 수행할 수 있다.
* 스칼라가 자바 문자열을 사용, 하지만 때로는 스칼라 컴파일러가 자바 문자열을 scala.collection.immutable.StringLike(http://bit.ly/18bCByX)로 감싸서 새로운 메서드를 추가하는 경우도 있음. -> format (인스턴스 메서드)
```scala
val s = "%02d: name = %s".format(5, "Dean Wampler")
```

* 자신만의 인터폴레이션을 정의할 수도 있다. -> 차후 암시(implicits)를 배우고 난 다음

## 3.14 트레이트: 스칼라 인터페이스와 혼합

* JAVA - interface : 자바8을 사용하지 않는 한, 메서드를 선언(declare) 할 수 있지만 정의(define) 할 수 없다. 또한 static 변수나 내포된 타입을 정의 할 수 있다.

* Scala - trait : 메서드를 선언하면서 원하면 정의까지 할 수 있는 인터페이스. 또한 트레이트에 인스턴스 필드를 선언하고 원한다면 타입값을 정의 할 수도 있다.

* trait 은 스칼라 언어에서 필수적인 요소 중에 하나인데, 이를 이용해서 코드의 재사용을 극대화 할 수 있다. 클래스의 상속 관계와는 다르게 여러개의 trait 을 섞어서 사용할 수 있다.

서비스 정의
```scala
class ServiceImportante(name: String) {
  def work(i: Int): Int = {
    println(s"ServiceImportante: Doing important work! $i")
    i+1
  }
}

val service1 = new ServiceImportante("uno")
(1 to 3) foreach (i => println(s"Result: ${service1.work(i)}"))
```

```scala
trait Logging {
  def info   (message:String): Unit
  def warning(message:String): Unit
  def error  (message:String): Unit
}

trait StdoutLogging extends Logging {
  def info    (message:String) = println(s"INFO:    $message")
  def warning (message:String) = println(s"WARNING: $message")
  def error   (message:String) = println(s"ERROR    $message")
}
```
Logging은 자바 인터페이스와 정확히 같다. JVM 바이트 코드에서는 구현까지도 인터페이스와 동일
```scala
val service2 = new ServiceImportante("dos") with StdoutLogging {
  override def work(i: Int): Int = {
    info(s"String work: i = $i")
    val result = super.work(i)
    info(s"Ending work: i = $i, result = $result")
    result
  }
}
(1 to 3) foreach (i => println(s"Result: ${service2.work(i)}"))
```

* 자바 Interface와의 차이 - Java언어의 interface 는 이 interface를 상속받는 클래스들의 뼈대를 제공해 주지만 정작 메소드 구현은 interface를 상속받는 클라이언트 클래스를 구현하는 개발자가 전부 구현해야 한다. 하지만 Scala언어에서의 trait은 이와 다르게 구체적인 함수가 구현되어 있어서 이를 사용하는 개발자는 특별히 mix(섞어서) 함수를 구현하지 않고 바로 사용할 수 있다는 장점이 있다.
* Java언어에서는 implements이지만 Scala언어에서는 그냥 extends 이다.
* 트레이트를 혼합하기 위해서 with라는 키워드를 사용한다.
* 스칼라에서 부모 클래스에서 정의한 구체적 매서드를 오버라이드 할 때 override 키워드를 명시한다.
* 자바나 다른 언어에서처럼 super.work를 사용해서 부모 클래스에 있는  work 메서드를 사용.
* 트레이트와 객체 합성에 대해서는 논의할 내용이 훨씬 많음. 나중에~~
* Scala 언어는 trait 을 이용하여 Java언어의 가벼운 interface 에 특정 구현된 함수를 이용하여 내용을 풍부하게 할 뿐만 아니라, stackable modification 을 제공하여 클라이언트 클래스가 상속관계를 이용하여 특정 함수를 override 하여 여러가지 코드를 실행하게 하는 방식이 아니라 선형적으로(linear) 특정 기능들을 수행하게 한다. 이는 프로그램을 작성할 때 특정 코드가 수정되어도 그 코드를 상속받는 클라이언트 클래스는 많은 상속 관계속에서 코드의 구조를 살펴볼 필요 없게 수정된 trait 만 살펴보도록 하는 개발의 편의성을 제공한다.

## 3.15 마치며 