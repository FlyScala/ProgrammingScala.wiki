# 2. 입력은 조금만, 일은 더 많이

## 2.1 세미콜론 

## 2.2 변수 정의

## 2.3 범위

## 2.4 부분 함수

## 2.5 메서드 선언
### 2.5.1 메서드의 기본 인자와 이름 붙은 인자

### 2.5.2 인자 목록이 여럿 있는 메서드

### 2.5.3 Future 맛보기

### 2.5.4 내포된 메서드 정의와 재귀


## 2.6 타입 정보 추론하기

## 2.7 예약어

## 2.8 리터럴 값
### 2.8.1 정수 리터럴

### 2.8.2 부동소수점 리터럴

### 2.8.3 불린 리터럴

### 2.8.4 문자 리터럴

### 2.8.5 문자열 리터럴

### 2.8.6 심벌 리터럴
### 2.8.7 함수 리터럴
### 2.8.8 튜플 리터럴

## 2.9 Option, Some, None: null 사용 피하기

## 2.10 봉인된 클래스 계층

## 2.11 파일과 이름공간으로 코드 구조화하기

## 2.12 타입과 멤버 임포트하기

* 스칼라 역시 자바와 같이 패키지 안의 선언을 사용하기 위해 임포트를 해야한다.
* 스칼라에서 선언을 임포트하는 방법 4가지가 있는데 아래 자바 소스를 임포트하는 4가지 방법으로 확인해보자.

```scala
import java.awt._     // '_'는 자바의 '*'와 같은 와일드카드이다.
import java.io.File   // 자바와 같이 개별 스칼라 클래스 및 자바의 타입 선언 가능하다.
import java.io.File._ // 자바의 File 클래스 내 정적 메서드, 필드를 임포트 한다.
import java.util.{Map, HashMap} // 패키지 내 특정 클래스 또는 클래스 내 정적 메서드,필드를 선택해서 임포틀 할 수 있다.
```

자바와 비교할 때 짚고 넘어갈 만한 부분만 다시 살펴보자.

* 첫번째 임포트 방법에서 스칼라가 와일드카드로 '_'를 사용하는 이유는 스칼라에서 '*'는 메서드명이 될 수 있기 때문이다.
 * 예를 들어 `import Foo.*`는 무슨 의미일까?
* 세번째 임포트 방법을 보면 자바와 달리 `import` 뒤에 `static` 키워드 없이 정적 필드 임포트가 가능하다.
 * 스칼라에서 정적 메서드,필드는 object타입 안에 선언하고, 스칼라에서 object 타입 역시 다른 타입과 같이 취급되기 때문?


스칼라만의 독특한 임포트 방법도 있다. 아래 예제를 보자

```scala
def stuffWithBigInteger() = {
  import java.math.BigInteger.{
    ONE => _,
    TEN,
    ZERO => JAVA_ZERO
  }

  println( "TEN: "+TEN)
  println( "10 + 0: "+TEN add JAVA_ZERO)
}
```

* 임포트 문은 어디에도 위치 가능, 위 예제처럼 메서드 안에 포함하여 임포트한 타입,메서드의 가시성을 한정시킬 수 있다.
* `ZERO => JAVA_ZERO`와 같이 별명 부여가 가능
 * 자바타입과의 충돌 막기 위한 장치로 꽤 자주 사용
* `ONE => _`과 같이 사용하지 않을 선언을 감추기도 가능
 * *몇몇 타입이나 메서드를 제외한 나머지 전부를 임포트할 때 이런 기법을 사용하라* 라고 하는데 잘 안됨

### 2.12.1 임포트는 상대적이다.
자바 임포트와 스칼라 임포트와의 차이점 중 하나: 스칼라 임포트는 *상대적*이라는 것

```scala
import scala.collection.mutable_  // 일반적인 임포트
import collection.immutable._     // 'scala' 패키지는 기본 import 되어 있음

// 상대적이라니 이렇게도 쓸 수는 있음
import collection._   
import immutable._

import _root_.scala.collection.parallel._ // 실제 최상위 패키지부터 시작하는 전체 경로
```

* [Quiz] scala가 기본 패키지로 임포트 되어 있다는 건 `import scala._`를 의미하는가?
* [Quiz] 그렇다면 기본적으로 scala 패키지 밑에 모든 패키지를 임포트 한다는 뜻이 아닌가?


### 2.12.2 패키지 객체

* 라이브러리 개발 시 API의 공개적 진입점을 어디에 노출하여 사용자가 임포트 하게 할지 결정이 필요
* 자바의 경우 패키지 안에 정의하는 것이 일반적
 * io 패키지 내 모든 타입을 임포트 => `import java.io.*;`
* 만약 json이라는 패키지와 JSON 클래스가 있고, 이 안에 정적 메서드를 사용해야 한다면
 * `static import com.example.json.JSON.*;`
* 위 예에서 스칼라라면 => `import com.example.json._`을 이미 설명했다.
 * *이 방법은 임포트 문 하나로 API 사용자가 필요한 모든 타입과 메서드, 값을 노출하게 됨*

> 그렇다면 어떻게 필요한 메서드, 값만을 노출시킬 수 있을까?

* 패키지 객체(package object)를 사용하면 됨

```scala
// src/com/example/json/package.scala   // 파일 이름은 관례적으로 package.scala 사용
package com.example                     // 부모 패키지 영역 선언

package object json {                   // package 키워드 사용 후 객체 명 기입
  class JSONObject { ... }              // 노출할 멤버 정의
  def fromString(string: String): JSONObject = { ... }
}
```

* scala 패키지의 소스: [package.scala](https://github.com/scala/scala/blob/v2.11.8/src/library/scala/package.scala)

* 다른 용도로 패키지 내의 모든 클래스들이 공유할 함수나, 변수 및 다른 코드를 넣을 때도 패키지 객체 사용 가능
* 내용 및 코드 참조 6.7. Putting Common Code in Package Objects in Scala cookbook
```scala
package object model {

  // field
  val MAGIC_NUM = 42

  // method
  def echo(a: Any) { println(a) }

  // enumeration
  object Margin extends Enumeration {
    type Margin = Value
    val TOP, BOTTOM, LEFT, RIGHT = Value
  }

  // type definition
  type MutableMap[K, V] = scala.collection.mutable.Map[K, V]
  val MutableMap = scala.collection.mutable.Map
}


package com.alvinalexander.myapp.model

object MainDriver extends App {

  // access our method, constant, and enumeration
  echo("Hello, world")
  echo(MAGIC_NUM)
  echo(Margin.LEFT)

  // use our MutableMap type (scala.collection.mutable.Map)
  val mm = MutableMap("name" -> "Al")
  mm += ("password" -> "123")
  for ((k,v) <- mm) printf("key: %s, value: %s\n", k, v)
}
```

## 2.13 추상 타입과 매개변수화한 타입

매개변수화한 타입이란? 
* 자바와 제네릭스와 거의 같다!
* 자바는 "<", ">"를 사용하지만, 스칼라는 메서드명에서 쓸 수 있어 "[","]" 사용
* `val strings: List[String] = List("one", "two", "three")`

* List[A]와 같은 컬렉션은 매개변수 A에 거의 모든 타입을 끼워넣을 수 있다.
 * 그렇지 않은 경우는 어떤 케이스일까?
* 이를 매개변수화한 다형성(parametric polymorphism)이라 함
 * http://www.scala-lang.org/api/current/#scala.collection.immutable.List
 * `sealed abstract class List[+A]`

* `+` 의미 : "B가 A의 서브타입일 경우 => List[B]도 List[A]의 *서브타입*", 공변성 타입지정
 * 어떤 함수 `f(list: List[Any])`가 있다면 이 함수에 `List[String]`을 넘겨도 잘 동작해야 함
* `-` 의미 : "B가 A의 서브타입일 경우 => List[B]가 List[A]의 *슈퍼타입*", 반공변성 타입지정
 * 다소 직관적이지 않지만 14.1절과 10.1.1에서 자세하게 살펴보자

[추상타입 방식](http://docs.scala-lang.org/ko/tutorials/tour/abstract-types)
* 추상 타입은 본성이 완전히 식별되지 않은 타입
* 다른 타입의 멤버로 선언 가능
* 매개변수화한 타입을 사용하는 수 많은 설계 문제에 사용 가능
* 추상타입, 매개변수화한 타입은 불필요하게 겹치지 않고 각각 특정 설계 문제를 해결할 수 있는 강점/약점이 존재

```scala
package com.example.types

import java.io.File

abstract class BulkReader {
  type In
  val source: In
  def read: String
}

class StringBulkReader(val source: String) extends BulkReader {
  override type In = String

  override def read: String = source
}

class FileBulkReader(val source: File) extends BulkReader {
  override type In = File

  override def read: String = {
    // 일부러 여기서 import 해 봄
    import java.io.FileInputStream
    import java.io.BufferedInputStream

    val in = new BufferedInputStream(new FileInputStream(source))
    val numBytes = in.available()
    val bytes = new Array[Byte](numBytes)
    in.read(bytes, 0, numBytes)
    new String(bytes)
  }
}
```

* `type`필드는 매개변수화한 타입의 타입 매개변수와 매우 비슷하게 동작
```scala
abstract class BulkReader[In] {
  val source: In
  ...
}

class StringBulkReader(val source: String) extends BulkReader[String] { ... }
 
class FileBulkReader(val source: File) extends BulkReader[File] { ... }
```

그렇다면 매개변수화한 타입 대신 타입 멤버를 사용하는 것의 이점은?
* 타입 매개변수가 매개변수화한 타입과 관계가 없는 경우 적절
 * List[A]는 A가 Int, String, Person등 어떤 것이어도 무관
 * http://www.artima.com/weblogs/viewpost.jsp?thread=270195
 * http://www.artima.com/scalazine/articles/scalas_type_system.html#abstracttypes

## 2.14 마치며

* 리터럴, 키워드, 파일 구성, 임포트 등 실용적 기본 확인
* 변수, 메서드, 클래스 선언 법
* null보단 Option

