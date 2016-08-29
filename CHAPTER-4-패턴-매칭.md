> 조우진: 1, 2, 3 조민규: 4, 5 LIM: 6 싱아형: 7, 8 김재진: 9, 10, 11 김도남: 12, 13, 14

# 4 패턴매칭

## 4.1 단순매치

## 4.2 매치 내의 값, 변수, 타입

## 4.3 시퀀스에 일치시키기

## 4.4 튜플에 일치시키기

## 4.5 케이스 절의 가드

## 4.6 케이스 클래스에 일치시키기

## 4.7 가변 인자 목록과 일치시키기

## 4.8 정규 표현식과 일치시키기

## 4.9 케이스 절의 변수 바인딩에 대해 더 살펴보고

## 4.10 타입 일치에 대해 더 살펴보기

## 4.11 봉인된 클래스 계층과 매치의 완전성

## 4.12 패턴 매칭의 다른 사용법
케이스 절이 아닌 경우에도 사용가능.

**값을 정의할 때 패턴 매칭을 사용할 수 있음**
```
// 한단계로 Person의 모든 필드를 추출하고 그 중 일부는 생략
case class Address(street: String, city: String, country: String)
case class Person(name: String, age: Int, address: Address)

val Person(name, age, Address(_, state, _)) = Person("Dean", 29, Address("1 Scala Way", "CA", "USA"))
// name: String = Dean
// age: Int = 29
// state: String = CA

// List도 마찬가지
val head +: tail = List(1,2,3)
// head: Int = 1
// tail: List[Int] = List(2, 3)

// MatchError
val Seq(a, b, c) = List(1,2,3,4)
// scala.MatchError: List(1, 2, 3, 4) (of class scala.collection.immutable.$colon$colon)... 42 elided

val Seq(a, b, c, _) = List(1,2,3,4)
// a: Int = 1
// b: Int = 2
// c: Int = 3
```

if 식에서도 패턴 매칭을 사용할 수 있다
```                                
// 왜 패턴 매칭인지 모르겠음 @.@?
val p = Person("Dean", 29, Address("1 Scala Way", "CA", "USA"))
if (p == Person("Dean", 29, Address("1 Scala Way", "CA", "USA"))) "yes" else "no"

// hashCode를 찍어보면 같은 값이 나옴. Structural Equality?
val p1 = Person("Dean", 29, Address("1 Scala Way", "CA", "USA"))
p1 ==  Person("Dean", 29, Address("1 Scala Way", "CA", "USA"))  // res1: Boolean = true
val p2 =  Person("Dean", 29, Address("1 Scala Way", "CA", "USA"))
p1 eq p2 // res3: Boolean = false                                 

// 위치 지정자 _ if식에서 사용 불가능
if (p == Person(_, 29, Address(_, _, "USA"))) "yes" else "no"
```

튜플 분해
```
def sum_count(ints: Seq[Int]) = (ints.sum, ints.size)
val (sum, count) = sum_count(List(1,2,3,4,5))
// sum: Int = 15
// count: Int = 5
```

for 내포
```
val dogBreeds = Seq(Some("Doberman"), None, Some("Yorkshire Terrier"),
                    Some("Dachshund"), None, Some("Scottish Terrier"),
                    Some("Great Dane"), None, Some("Portuguese Water Dog"))
for {
  Some(breed) <- dogBreeds
  upcaseBreed = breed.toUpperCase()
} println(upcaseBreed)

// DOBERMAN
// YORKSHIRE TERRIER
// DACHSHUND
// SCOTTISH TERRIER
// GREAT DANE
// PORTUGUESE WATER DOG
```

인자가 복잡한 함수 리터럴을 쉽게 사용하도록 만드는 예
```
case class Address(street: String, city: String, country: String)
case class Person(name: String, age: Int)

val as = Seq(
  Address("1 Scala Lane", "Anytown", "USA"),
  Address("2 Clojure Lane", "Othertown", "USA"))
val ps = Seq(
  Person("Buck Trends", 29),
  Person("Clo Jure", 28))

val pas = ps zip as

// 나쁜 예
pas map { tup =>
  val Person(name, age) = tup._1
  val Address(street, city, country) = tup._2
  s"$name (age: $age) lives at $street, $city, in $country"
}

// 좋은 예 (Partial Function)
pas map {
  case (Person(name, age), Address(street, city, country)) =>
    s"$name (age: $age) lives at $street, $city, in $country"
}
```

정규 표현식을 사용한 패턴 매칭
(복잡한 문장은 20장의 파서 라이브러리를 고려할것)
```
val cols = """\*|[\w, ]+"""
val table = """\w+"""
val others = """.*"""
// 인터폴레이션 사용시 \s 대신 \\s 사용 주의
val selectRE = s"""SELECT\\s*(DISTINCT)?\\s+($cols)\\s*FROM\\s+($table)\\s*($others)?;""".r

val selectRE(distinct1, cols1, table1, otherClauses) =  "SELECT DISTINCT * FROM atable;"
// distinct1: String = DISTINCT
// cols1: String = *
// table1: String = atable
// otherClauses: String = ""

val selectRE(distinct2, cols2, table2, otherClauses) =  "SELECT col1, col2 FROM atable;"
// distinct2: String = null
// cols2: String = "col1, col2 "
// table2: String = atable
// otherClauses: String = ""
```

## 4.13 패턴 매칭에 대한 설명을 마치며
* 패턴 매칭은 데이터 구조에서 데이터를 뽑아내는 강력한 절차다.
* 정보를 정제된 방식으로 추출해야 하는 경우 패턴 매칭을 고려
  * 노출 상태를 제어하기위해 unapply 메서드를 원하는 대로 변경 가능
* 패턴 매치문을 설계하는 경우 기본 case절에 의존하는 부분을 조심 
* for 내장과 함께 패턴 매칭은 스칼라 코드를 간결하면서 강력하게 만들어줌

## 4.14 마치며
* 패턴 매칭은 구조로부터 데이터를 뽑아내는 유연하고 간결한 기법이다.

cf. 추출에만 한정해서 패턴 매칭을 요약하는 것이 너무 아쉬움
* 패턴 매칭은 가장 범용적인(general) 형태의 플로우 컨트롤
  * if-else
  * switch
* 반복, 재귀
  * for, foreach (+ with, break)
  * while
  * recursion
를 모두 포함하는 아주 강력한 함수형 프로그래밍 기법.