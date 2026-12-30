# Python Day 6 · Python 함수 (함수·lambda·데코레이터) — 요약

> 수업자료: `Python Day 6 · Python 함수.pdf` (42쪽)

---

## 1. 함수

자주 쓰는 코드를 하나로 묶어 **이름을 붙인 것**. 한 번 만들어 두면 이름만 불러서 몇 번이든 쓸 수 있고, 기준이 바뀌어도 한 곳만 고치면 된다.

- **내장함수**: 파이썬이 미리 만들어 둔 함수. `print()`, `len()`, `max()` 등
- **내가 만드는 함수**: `def`로 직접 정의한다. 이름은 보통 동사로 시작한다. `calculate_bmi()`, `classify_bp()` 등

### 정의하고 호출하기
```python
def greet():                           # 정의: 등록만 하고 실행은 안 함
    print("안녕하세요, 저는 홍길동입니다.")

greet()                                # 호출: 이때 실행됨
```

> ⚠️ 정의한 셀을 **먼저 실행**해야 호출할 수 있다. 괄호 없이 `greet`만 쓰면 함수 자체를 가리킬 뿐 실행되지 않는다.

> 💡 본문을 아직 못 정했으면 `pass`로 자리를 채운다. 비워 두면 에러가 난다. `if`, `for`, `class`에서도 쓸 수 있다.

### 매개변수와 인수
| 용어 | 뜻 | 예 |
|---|---|---|
| 매개변수 (parameter) | 함수를 **만들 때** 괄호 안에 쓰는 변수 이름 | `name`, `age` |
| 인수 (argument) | 함수를 **부를 때** 넣는 실제 값 | `"철수"`, `20` |

```python
def show_info(name, age):
    print(f"{name}, {age}세")

show_info("철수", 20)                  # 철수, 20세
show_info(20, "철수")                  # 20, 철수세  ← 순서대로 들어가므로 뒤바뀜
```

### 인수를 넣고 받는 여러 방법
| 방법 | 형태 | 특징 |
|---|---|---|
| 위치 인수 | `f(70, 1.75)` | 순서대로 들어간다 |
| 키워드 인수 | `f(height=1.75, weight=70)` | 이름을 적으므로 순서가 바뀌어도 된다 |
| 기본값 | `def f(temp, threshold=38.0):` | 인수를 생략하면 기본값을 쓴다 |
| `*args` | `def f(*values):` | 몇 개든 받아 **튜플**로 모은다 |
| `**kwargs` | `def f(**info):` | `이름=값`을 몇 개든 받아 **딕셔너리**로 모은다 |

```python
def greet_to(name, message="안녕하세요"):
    print(f"{message}, {name}님!")

greet_to("철수")                       # 안녕하세요, 철수님!
greet_to("영희", "반갑습니다")          # 반갑습니다, 영희님!

def average(*values):
    return sum(values) / len(values)

print(average(120, 125, 130, 128))     # 125.75

def make_record(patient_id, **info):
    record = {"id": patient_id}
    for key, value in info.items():
        record[key] = value
    return record

print(make_record("P001", age=45, sex="M"))    # {'id': 'P001', 'age': 45, 'sex': 'M'}
```

> ⚠️ 순서를 어기면 `SyntaxError`가 난다. 만들 때 **기본값이 있는 매개변수는 뒤쪽**에, 부를 때 **키워드 인수는 위치 인수 뒤**에 쓴다.

> 🎯 **영상 AI에서는**: 라이브러리 함수는 기본값이 많아서 바꾸고 싶은 것만 키워드 인수로 넣는다. 예: `train(data, epochs=50, batch_size=32)`

---

## 2. `return`: 결과 돌려주기

### ⭐ `print`와 `return`의 차이
| | `print` | `return` |
|---|---|---|
| 하는 일 | 화면에 **보여 주기만** 한다 | 함수를 부른 곳으로 값을 **돌려준다** |
| 저장·계산에 다시 쓰기 | ❌ | ✅ |

```python
def add_print(a, b):
    print(a + b)

def add_return(a, b):
    return a + b

result1 = add_print(1, 1)              # 2 (함수 안의 print가 출력)
result2 = add_return(2, 2)             # 아무것도 출력되지 않음
print(result1)                         # None
print(result2)                         # 4
```

> 💡 `return`이 없는 함수는 `None`(값이 없음)을 돌려준다.

### `return`을 만나면 함수가 끝난다
아래 코드는 실행되지 않는다. 그래서 `else` 없이도 "나머지는 정상"을 쓸 수 있다.

```python
def check_temp(temp):
    if temp >= 38.0:
        return "발열"                  # 여기서 함수 끝
    return "정상"                      # 위의 return을 만나지 않았을 때만 실행

print(check_temp(39))                  # 발열
print(check_temp(36.5))                # 정상
```

### 여러 값 돌려주기
쉼표로 쓰면 **튜플**로 돌려준다. 받을 때 변수 여러 개로 언패킹한다.

```python
def min_max(values):
    return min(values), max(values)

low, high = min_max([160, 153, 178, 143, 182])
print(low, high)                       # 143 182
```

> 🎯 **영상 AI에서는**: `image, label = load_sample(index)`처럼 영상과 정답을 함께 돌려받는 코드가 많다.

---

## 3. 함수에 설명 달기

### 타입 힌트
매개변수와 반환값이 어떤 타입인지 적어 두는 표시. 매개변수는 `이름: 타입`, 반환값은 `-> 타입`.

```python
def calculate_bmi(weight: float, height: float) -> float:
    return weight / height ** 2
```

| 타입 힌트 | 뜻 |
|---|---|
| `int` / `float` / `str` / `bool` | 정수 / 실수 / 문자열 / 참·거짓 |
| `list[int]` | 정수가 들어 있는 리스트 |
| `dict[str, float]` | 키는 문자열, 값은 실수인 딕셔너리 |
| `tuple[int, int]` | 정수 2개짜리 튜플 |
| `None` | 돌려주는 값이 없음 |
| `str \| None` | 문자열 또는 `None` |

> ⚠️ 타입 힌트는 **설명일 뿐 강제하지 않는다.** `a: int`라고 적어도 `add("3", "5")`는 에러 없이 `"35"`가 된다. 그래도 읽기 쉬워지고, VS Code의 자동 완성과 경고에 도움이 된다.

### Docstring
함수 바로 아래에 `"""설명"""`을 쓰면 함수의 설명서가 되고, `help(함수이름)`으로 볼 수 있다. **단위나 사용 조건**을 적어 두면 잘못된 입력을 줄일 수 있다.

```python
def calculate_bmi(weight, height):
    """체질량지수(BMI)를 계산한다.

    weight: 체중 (kg)
    height: 키 (m)  ← cm가 아님에 주의!
    반환: BMI (kg/m²)
    """
    return weight / height ** 2

help(calculate_bmi)
```

---

## 4. 변수의 범위 (LEGB 규칙)

변수 이름을 **안쪽에서 바깥쪽으로** L → E → G → B 순서로 찾는다. 가장 먼저 찾은 것을 쓰고, 끝까지 없으면 `NameError`가 난다.

| 순서 | 범위 | 뜻 |
|---|---|---|
| 1 | **L**ocal (지역) | 지금 실행 중인 함수 안. 매개변수도 포함 |
| 2 | **E**nclosing (감싸는 함수) | 함수 안에 함수가 있을 때 바깥쪽 함수 안 |
| 3 | **G**lobal (전역) | 함수 밖, 파일의 맨 바깥 |
| 4 | **B**uilt-in (내장) | 파이썬이 미리 만들어 둔 이름. `print`, `max` 등 |

```python
a = 10
b = 20

def outer():
    b = 200
    def inner():
        a = 1
        print("inner:", a, b)          # inner: 1 200    (a는 L, b는 E)
    inner()
    print("outer:", a, b)              # outer: 10 200   (a는 G, b는 L)

outer()
print("global:", a, b)                 # global: 10 20
```

| 하려는 일 | 결과 |
|---|---|
| 함수 안에서 전역 변수 **읽기** | ✅ 가능 |
| 함수 밖에서 지역 변수 쓰기 | ❌ `NameError` |
| 함수 안에서 전역 변수에 **대입**하기 (`count = count + 1`) | ❌ `UnboundLocalError`. `count`를 새 지역 변수로 보기 때문 |

> ⚠️ `global` 키워드로 전역 변수를 바꿀 수는 있지만 권장하지 않는다.

> ⚠️ `max`, `sum`, `len`, `list`, `str`, `id`, `input` 같은 내장 이름을 변수 이름으로 쓰지 않는다. 전역이 내장보다 먼저 찾아져 내장함수가 가려진다. 이미 덮어썼다면 `del max`로 지운다.

---

## 5. 함수 조합하기

작은 함수를 여러 개 만들고, 함수 안에서 다른 함수를 불러 조합한다.

```python
def bmi(weight, height):
    return weight / height ** 2

def classify_bmi(value):
    if value >= 25:
        return "비만"
    elif value >= 23:
        return "비만전단계"
    elif value >= 18.5:
        return "정상"
    else:
        return "저체중"

def bmi_report(name, weight, height):  # 작은 함수 두 개를 조합
    value = bmi(weight, height)
    return f"{name}: BMI {value:.1f} ({classify_bmi(value)})"

print(bmi_report("김철수", 82, 1.75))   # 김철수: BMI 26.8 (비만)
```

> 🎯 **영상 AI에서는**: 전처리 과정도 함수의 조합이다. `load_image`(불러오기) → `crop`(자르기) → `resize`(크기 맞추기) → `normalize`(0~1로 정규화) → `model`(예측)

---

## 6. lambda 함수

`def` 없이 **한 줄로** 만드는 간단한 함수. 형태: `lambda 매개변수: 돌려줄 값`

```python
square = lambda x: x ** 2
add = lambda a, b: a + b
print(square(5), add(3, 5))            # 25 8
```

> ⚠️ `return`을 쓰지 않는다. 콜론 뒤의 값이 자동으로 돌려진다. 복잡하면 `def`를 쓴다.

### 정렬·최댓값·최솟값의 기준 정하기 (`key=`)
`key` 함수가 돌려주는 값을 기준으로 비교한다. 목록에서 하나씩 꺼낸 값이 `p`에 들어간다.

```python
patients = [
    {"name": "김철수", "age": 67},
    {"name": "이영희", "age": 34},
    {"name": "박민수", "age": 52},
]
by_age = sorted(patients, key=lambda p: p["age"])                 # 어린 순
by_age_desc = sorted(patients, key=lambda p: p["age"], reverse=True)    # 나이 많은 순
youngest = min(patients, key=lambda p: p["age"])

print([p["name"] for p in by_age])        # ['이영희', '박민수', '김철수']
print([p["name"] for p in by_age_desc])   # ['김철수', '박민수', '이영희']
print(youngest["name"])                   # 이영희
```

> 🎯 **영상 AI에서는**: 분류 AI가 내놓은 확률 중 가장 높은 진단을 고르는 것을 **argmax**라고 한다.

```python
probs = {"정상": 0.08, "폐렴": 0.71, "결핵": 0.15, "폐암": 0.06}
prediction = max(probs, key=lambda k: probs[k])
print(prediction)                      # 폐렴
```

### `map()`과 `filter()`
결과를 보려면 `list()`로 감싼다. 파이썬에서는 보통 컴프리헨션을 더 많이 쓴다.

| | 하는 일 | map / filter | 컴프리헨션 |
|---|---|---|---|
| `map` | 모든 값을 변환 | `list(map(lambda n: n * 2, numbers))` | `[n * 2 for n in numbers]` |
| `filter` | 조건에 맞는 값만 | `list(filter(lambda n: n % 2 == 0, numbers))` | `[n for n in numbers if n % 2 == 0]` |

---

## 7. 데코레이터

원래 함수는 그대로 두고 **앞뒤에 기능을 덧붙여 주는 함수**. 선물(원래 함수)에 포장지(추가 기능)를 씌우는 것과 같다. 함수 자체(`greet`, 괄호 없음)를 다른 함수에 넘겨줄 수 있어서 가능하다.

```python
import time

def timer(func):                       # ① 꾸밀 함수를 받는다
    def wrapper():                     # ② 포장지 역할을 할 새 함수
        start = time.time()
        func()                         # ③ 원래 함수 실행
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")
    return wrapper                     # ④ 포장한 함수를 돌려준다 (괄호 없음)

@timer                                 # greet = timer(greet)와 같은 의미
def greet():
    print("안녕하세요!")

greet()                                # 안녕하세요! → 실행 시간: 0.00001초 (매번 다름)
```

> ⚠️ `@timer`는 괄호 없이 쓴다. `@timer()`라고 쓰면 `timer`를 먼저 실행해 버려서 에러가 난다.

> 💡 지금은 "`@`가 붙어 있으면 함수에 기능을 덧씌운 것"이라고 읽을 수 있으면 충분하다. 앞으로 `@property`(클래스), `@st.cache_data`(Streamlit), `@torch.no_grad()`(PyTorch) 등을 만나게 된다.

---

## 자주 만나는 에러와 실수

✍️ 표시는 오늘 실습에서 직접 겪은 것이다.

| 에러 / 증상 | 원인 | 해결 |
|---|---|---|
| ✍️ `NameError: name 'add_print' is not defined` | 함수를 정의한 `def` 셀을 실행하지 않음 (왼쪽 표시가 `[ ]`) | `def` 셀을 먼저 `Shift + Enter` |
| ✍️ `NameError: name 'patients' is not defined` | 데이터를 만드는 셀을 실행하지 않음 | 위에서부터 차례로 실행하거나 모두 실행(Run All) |
| ✍️ 에러는 없는데 출력이 안 나옴 | 호출과 `print`가 함수 안, `return` 아래에 들여쓰기 됨 | `Shift + Tab`으로 맨 왼쪽에 붙이기 |
| ✍️ `SyntaxError: invalid syntax` (`a 10`) | 코드가 아닌 메모를 코드 셀에서 실행함 | 마크다운 셀로 바꾸기 (`M`). 대입은 `a = 10` |
| `None`이 출력됨 | 함수에 `return`이 없음 | `print` 대신 `return` 쓰기 |
| `NameError: name 'result' is not defined` | 함수 안에서 만든 지역 변수를 밖에서 씀 | `return`으로 돌려받아 저장 |
| `UnboundLocalError` | 함수 안에서 전역 변수에 대입함 | 매개변수로 받고 `return`으로 돌려주기 |
| `TypeError: 'int' object is not callable` | `max = 100`처럼 내장함수 이름을 덮어씀 | `del max` 후 다른 이름 쓰기 |

---

## 한눈에 정리

| 주제 | 핵심 |
|---|---|
| 함수 정의 | `def 이름(매개변수):` + 들여쓰기. 호출해야 실행됨 |
| 매개변수 / 인수 | 만들 때 쓰는 이름 / 부를 때 넣는 값 |
| `return` | 값을 돌려주고 함수를 끝냄. 없으면 `None` |
| 여러 값 돌려주기 | `return a, b` → 튜플 → `x, y = f()` |
| 기본값 / 키워드 인수 | `def f(temp, threshold=38.0)` / `f(weight=70, height=1.75)` |
| `*args` / `**kwargs` | 튜플로 모음 / 딕셔너리로 모음 |
| 타입 힌트 / docstring | 타입 표시(강제 아님) / `"""설명"""`, `help()`로 확인 |
| LEGB | 지역 → 감싸는 함수 → 전역 → 내장 순서로 이름을 찾음 |
| `lambda` | `lambda x: x * 2` 한 줄 함수 |
| `key=` | `sorted`, `max`, `min`의 기준 정하기. argmax |
| `map` / `filter` | 모두 변환 / 골라내기. `list()`로 감싸야 보임 |
| 데코레이터 | `@deco` = `f = deco(f)`. 원래 함수에 기능을 덧씌움 |
