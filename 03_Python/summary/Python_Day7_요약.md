# Python Day 7 · 객체지향 프로그래밍 I (클래스·객체) — 요약

> 수업자료: `Python Day 7 · 객체지향 프로그래밍 I (1).pdf` (30쪽)

---

## 1. 객체란?

파이썬에서 다루는 데이터 하나하나가 **객체(object)**다. 변수는 객체에 붙인 이름표이고, 같은 객체를 가리키는 이름표는 `id()` 값이 같다.

객체는 데이터뿐 아니라 그 데이터를 다루는 기능도 가진다.

| | 뜻 | 반려견 | 리스트 `[3, 1, 2]` |
|---|---|---|---|
| **속성** (데이터) | 어떤 값을 가지고 있나? | 이름, 나이, 몸무게 | 저장된 값 3, 1, 2 |
| **메서드** (기능) | 어떤 동작을 할 수 있나? | 밥 먹기, 산책하기 | `append()`, `sort()` |

```python
name = "pneumonia"
print(name.upper())                    # PNEUMONIA  ← 문자열 객체가 가진 메서드
print(type(name))                      # <class 'str'>
```

> 💡 숫자, 문자열, 리스트는 파이썬이 미리 만들어 둔 객체다. 이제는 **클래스**로 내 객체를 직접 설계한다.

---

## 2. 클래스란?

객체를 만들기 위한 **설계도**. 어떤 속성과 메서드를 가질지 한곳에 적어 둔 틀이다.

- **클래스** = 빈 반려동물 등록 양식 (이름 ___, 종류 ___, 나이 ___)
- **객체** = 양식을 한 장 꺼내 채운 것 (초코, 강아지, 3살)

양식 하나로 객체를 몇 개든 만들 수 있고, `dog1.age`를 바꿔도 `cat1.age`는 그대로다.

### 클래스가 필요한 이유
| 관리 방법 | 불편한 점 / 좋은 점 |
|---|---|
| ① 변수로 하나씩 | 2마리면 변수 6개, 100마리면 300개 |
| ② 딕셔너리 + 함수 | 데이터와 기능이 떨어져 있고, `eat(dog1)`처럼 매번 넘겨줘야 하며, 키 이름을 틀리기 쉽다 |
| ③ **클래스** | 데이터와 기능이 객체 안에 함께 있다. `dog1.eat()`처럼 점(`.`)으로 부른다 |

> 🎯 **AI 개발에서는**: 데이터 처리, 모델, 예측 결과 관리처럼 관련된 데이터와 기능을 하나로 묶어 관리한다. AI 라이브러리를 이해하는 데도 도움이 된다.

### 용어 정리
| 용어 | 뜻 | 예 |
|---|---|---|
| 클래스 (class) | 객체를 만드는 설계도 | `class Animal:` |
| 객체 (object) | 클래스로 만든 실제 대상 | `dog1` |
| 인스턴스 (instance) | 객체와 같은 말. 어느 클래스에서 만들어졌는지 강조할 때 쓴다 | `dog1`은 `Animal`의 인스턴스 |
| 속성 (attribute) | 객체가 가진 데이터 | `dog1.name` |
| 메서드 (method) | 클래스 안에 정의한 함수 | `dog1.human_age()` |
| 생성자 (constructor) | 객체를 만들 때 자동으로 실행되는 메서드 | `def __init__(self, name):` |
| `self` | 메서드를 호출한 그 객체 자신 | `self.name = name` |

> 💡 점 뒤에 **괄호가 없으면 속성**(`dog1.age`), **괄호가 있으면 메서드**(`dog1.human_age()`)다.

---

## 3. 클래스 정의하고 객체 만들기

```python
class Animal:
    pass                               # 아직 내용 없음

dog1 = Animal()                        # 객체 만들기: 클래스 이름 뒤에 괄호
cat1 = Animal()

print(type(dog1))                      # <class '__main__.Animal'>
print(dog1 is cat1)                    # False  ← 서로 다른 객체
```

| 이름 짓는 법 | 쓰는 곳 | 예 |
|---|---|---|
| PascalCase | 클래스 | `Animal`, `VaccineRecord` |
| snake_case | 함수·변수 | `human_age`, `add_vaccine` |

> 💡 `==`는 두 **값**이 같은지, `is`는 두 변수가 **같은 객체**를 가리키는지 비교한다.

---

## 4. ⭐ 생성자 `__init__`와 `self`

`__init__`은 객체가 만들어진 직후 **자동으로 실행**되어 속성의 처음 값을 정한다. `self`는 지금 메서드를 실행하는 객체 자신이다.

```python
class Animal:
    def __init__(self, name):
        self.name = name               # 받은 name을 이 객체에 저장
        print(f"{self.name} 등록 완료!")

dog1 = Animal("초코")                  # 초코 등록 완료!   (self = dog1)
cat1 = Animal("나비")                  # 나비 등록 완료!   (self = cat1)
print(dog1.name, cat1.name)            # 초코 나비
```

### 생성자의 특징
1. 객체를 만들 때마다 자동으로 한 번 실행된다. 직접 부르지 않는다.
2. `self`를 뺀 필수 매개변수에 맞게 인수를 넣어야 한다. 빠뜨리면 `TypeError`가 나서 실수를 막아 준다.
3. 기본값을 줄 수 있다.
4. 매개변수로 받지 않은 속성도 만들 수 있다. 모두 같은 값으로 시작할 때 쓴다.
5. `return`으로 값을 돌려주지 않는다.
6. 생략할 수 있다. 그러면 속성이 없는 빈 객체가 만들어진다.

```python
class Animal:
    def __init__(self, name, age=0, species="강아지"):
        self.name = name
        self.age = age
        self.species = species
        self.vaccines = []             # 처음엔 누구나 빈 접종 기록

dog1 = Animal("초코")
dog2 = Animal("보리", age=1)           # 키워드 인수도 가능
cat1 = Animal("나비", "고양이", 5)      # ⚠️ 순서가 틀려 age에 "고양이"가 들어감

print(dog1.name, dog1.age, dog1.species)    # 초코 0 강아지
print(dog2.name, dog2.age, dog2.species)    # 보리 1 강아지
print(cat1.name, cat1.age, cat1.species)    # 나비 고양이 5
```

### `self`의 특징
- 메서드의 **첫 번째 매개변수**로 쓴다. 호출할 때는 파이썬이 자동으로 넣어 주므로 생략한다.
- `self.name`으로 객체의 속성을, `self.메서드이름()`으로 같은 객체의 다른 메서드를 쓴다.
- 예약어는 아니라서 이름을 바꿀 수는 있지만 `self`를 쓰는 것이 관례다.

### ⚠️ 자주 하는 실수
| 잘못 쓴 코드 | 결과 | 바른 코드 |
|---|---|---|
| `name = name` | 지역 변수가 되어 사라짐 | `self.name = name` |
| `def __init__(name):` | `self`가 없어 `TypeError` | `def __init__(self, name):` |
| `def _init_(self, name):` | 밑줄이 하나씩이라 자동 실행 안 됨 | 앞뒤로 밑줄 **2개씩** |

---

## 5. 클래스 속성과 인스턴스 속성

| | 클래스 속성 | 인스턴스 속성 |
|---|---|---|
| 만드는 위치 | 클래스 안, 메서드 바깥 | 메서드 안 (주로 `__init__`) |
| 만드는 방법 | `clinic = "새싹 동물병원"` | `self.name = name` |
| 저장 개수 | 클래스에 1개 (모두 공유) | 객체마다 1개씩 |
| 접근 방법 | `Animal.clinic` 또는 `dog1.clinic` | `dog1.name` (객체로만) |
| 언제 쓰나 | 공통인 값, 전체 개수 세기 | 객체마다 다른 값 |

```python
class Animal:
    clinic = "새싹 동물병원"            # 클래스 속성
    count = 0

    def __init__(self, name):
        self.name = name               # 인스턴스 속성
        Animal.count += 1              # 객체가 만들어질 때마다 1 증가

dog1 = Animal("초코")
cat1 = Animal("나비")
dog2 = Animal("보리")
print(Animal.count)                    # 3
```

### 클래스 속성 바꾸기
```python
Animal.clinic = "새싹 24시 동물병원"    # 클래스 이름으로 바꾸면 모두에게 반영
print(dog1.clinic)                     # 새싹 24시 동물병원

dog1.clinic = "행복 동물병원"           # ⚠️ dog1에게만 새 인스턴스 속성이 생김
print(dog1.clinic)                     # 행복 동물병원
print(cat1.clinic)                     # 새싹 24시 동물병원
print(Animal.clinic)                   # 새싹 24시 동물병원
```

> ⚠️ 클래스 속성을 바꿀 때는 객체가 아니라 **클래스 이름**으로 바꾼다.

---

## 6. 메서드의 종류

| | 인스턴스 메서드 | 클래스 메서드 | 정적 메서드 |
|---|---|---|---|
| 표시 | 없음 | `@classmethod` | `@staticmethod` |
| 첫 번째 매개변수 | `self` (이 객체) | `cls` (클래스 자신) | 없음 |
| 접근할 수 있는 것 | 객체 속성, 클래스 속성 | 클래스 속성 | 객체·클래스 데이터를 쓰지 않음 |
| 호출 방법 | `dog1.human_age()` | `Animal.total_count()` | `Animal.is_valid_age(5)` |
| 언제 쓰나 | 객체마다 다른 데이터를 쓸 때 | 클래스 전체와 관련된 일 | 관련은 있지만 객체 데이터가 필요 없는 기능 |

```python
class Animal:
    count = 0

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Animal.count += 1

    def human_age(self):               # 인스턴스 메서드
        return self.age * 7

    @classmethod
    def total_count(cls):              # 클래스 메서드
        return cls.count

    @staticmethod
    def is_valid_age(age):             # 정적 메서드
        return isinstance(age, int) and 0 <= age <= 30

dog1 = Animal("초코", 3)
cat1 = Animal("나비", 5)
print(dog1.human_age())                # 21
print(Animal.total_count())            # 2
print(Animal.is_valid_age(50))         # False
print(Animal.is_valid_age("세살"))      # False
```

> 💡 `isinstance(값, 자료형)`은 값이 그 자료형이면 `True`, 아니면 `False`를 돌려준다.

> 💡 `@`로 시작하는 줄은 Day 6에서 배운 데코레이터다.

---

## 7. 종합 실습: 환자 클래스

클래스 속성, 인스턴스 속성, 메서드를 모두 쓴 예. `summary()` 안에서 `self.bmi()`로 다른 메서드를 부른다.

```python
class Patient:
    clinic = "새싹내과의원"
    count = 0

    def __init__(self, patient_id, name, age, sex, height_cm, weight_kg):
        self.patient_id = patient_id
        self.name = name
        self.age = age
        self.sex = sex
        self.height_cm = height_cm
        self.weight_kg = weight_kg
        Patient.count += 1

    def bmi(self):
        height_m = self.height_cm / 100        # cm → m
        return round(self.weight_kg / height_m ** 2, 1)

    def is_minor(self):
        return self.age < 19

    def summary(self):
        return f"[{self.patient_id}] {self.name} ({self.age}세, {self.sex}) BMI {self.bmi()}"

minjun = Patient("P001", "김민준", 45, "남", 175, 82)
haeun = Patient("P005", "정하은", 16, "여", 160, 48)

print(minjun.summary())                # [P001] 김민준 (45세, 남) BMI 26.8
print(haeun.summary())                 # [P005] 정하은 (16세, 여) BMI 18.7
print(haeun.is_minor())                # True
print(Patient.clinic, "등록 환자 수:", Patient.count)    # 새싹내과의원 등록 환자 수: 2
```

---

## 자주 만나는 에러와 실수

✍️ 표시는 오늘 실습에서 직접 겪었거나 내 코드에 있던 실수다.

| 에러 / 증상 | 원인 | 해결 |
|---|---|---|
| ✍️ `SyntaxError: incomplete input` | `return ("...`에서 여는 괄호를 닫지 않음 | 괄호를 지우거나 닫기 |
| ✍️ `{self.name}`이 글자 그대로 나옴 | 문자열 앞에 `f`를 빠뜨림 | `f"..."`로 쓰기 |
| ✍️ `NameError: name 'patient' is not defined` | 클래스 이름의 대소문자가 다름 | `Patient.count += 1` |
| ✍️ `NameError: name 'Patient' is not defined` | 클래스 셀이 에러로 실패했거나 실행되지 않음 | 클래스 셀을 고쳐서 먼저 실행 |
| ✍️ `count`가 만든 객체 수보다 적음 | 객체를 만든 뒤 클래스 셀을 다시 실행해 `count`가 0이 됨 | 클래스 셀부터 순서대로 다시 실행 |
| `count`가 만든 객체 수보다 많음 | 객체를 만드는 셀을 여러 번 실행함 | 클래스 셀부터 순서대로 한 번씩 실행 |
| ✍️ `TypeError: ... missing 2 required positional arguments` | `Animal()`처럼 필수 인수를 빠뜨림 | 필요한 값을 모두 넣기 |
| `AttributeError: ... has no attribute 'name'` | `self.name = name`에서 `self.`을 빠뜨림 | `self.` 붙이기 |

---

## 한눈에 정리

| 주제 | 핵심 |
|---|---|
| 객체 | 속성(데이터)과 메서드(기능)를 가진 하나의 대상. 문자열·리스트도 객체 |
| 클래스 / 객체 | 설계도 / 설계도로 만든 실제 대상. 객체 = 인스턴스 |
| 정의와 생성 | `class Animal:` / `dog1 = Animal(...)` |
| `__init__` | 객체를 만들 때 자동 실행. 속성의 처음 값 설정 |
| `self` | 메서드를 호출한 그 객체 자신. 호출할 때는 생략 |
| 속성 / 메서드 | `dog1.name` / `dog1.human_age()` |
| 클래스 속성 | 모든 객체가 공유. `Animal.count`처럼 클래스 이름으로 바꿈 |
| 인스턴스 속성 | 객체마다 따로. `self.이름 = 값` |
| 인스턴스 메서드 | `self`로 객체의 데이터를 사용 |
| 클래스 메서드 | `@classmethod`, `cls`로 클래스 속성을 사용 |
| 정적 메서드 | `@staticmethod`, `self`·`cls` 없이 동작 |
