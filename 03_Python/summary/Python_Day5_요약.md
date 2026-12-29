# Python Day 5 · Python 반복문 (while·for·컴프리헨션) — 요약

> 수업자료: `Python Day 5 · Python 반복문.pdf` (45쪽)

---

## 1. while문

"~하는 동안"이라는 뜻. **조건이 참인 동안** 블록을 반복하고, 거짓이 되면 멈춘다.

### 기본 구조와 3요소
```python
count = 1                              # ① 시작값
while count <= 3:                      # ② 조건
    print(f"스쿼트 {count}세트 완료")
    count += 1                         # ③ 변화 (조건이 언젠가 거짓이 되도록)
print("스트레칭 시작")                  # 반복이 끝난 뒤 한 번만 실행
```

> ⚠️ `count += 1`을 빠뜨리면 조건이 계속 참이라 **무한 루프**에 빠진다. 정지 방법: Colab ■ 버튼 / 터미널 `Ctrl + C`

### `break`와 `continue`
| | 하는 일 |
|---|---|
| `break` | 조건과 상관없이 반복문을 **즉시 끝낸다** |
| `continue` | 아래 코드를 건너뛰고 **다음 반복으로** 넘어간다 |

```python
numbers = [1, 3, 5, 7, 9]
i = 0
while i < len(numbers):
    if numbers[i] == 5:
        print("5를 찾았습니다!")
        break                          # 7, 9는 확인하지 않음
    print(f"{numbers[i]}은 5가 아닙니다.")
    i += 1
```

```python
numbers = [1, 2, 3, 4, 5]
i = 0
while i < len(numbers):
    num = numbers[i]
    i += 1                             # continue보다 위에!
    if num % 2 == 0:
        continue                       # 짝수는 건너뜀
    print(num)                         # 1, 3, 5
```

> ⚠️ while에서 `i += 1`은 **`continue`보다 위에** 있어야 한다. 아래에 있으면 `continue`를 만났을 때 `i`가 늘지 않아 무한 루프가 된다.

### 일부러 쓰는 무한 루프: `while True` + `break`
언제 끝날지 모르지만 특정 조건이 되면 끝내는 반복에 쓴다.

```python
weight = 78.0
weeks = 0
while True:
    if weight <= 75.0:                 # 목표 체중 도달
        break
    weight -= 0.5
    weeks += 1
print(f"목표 체중 도달: {weeks}주 후, 체중 {weight}kg")    # 6주 후, 체중 75.0kg
```

**올바른 값이 들어올 때까지 다시 묻기**: `input()`의 결과는 항상 문자열이므로 `int()`, `float()`로 바꾼다.

```python
while True:
    temp = float(input("체온을 입력하세요 (30~45): "))
    if 30 <= temp <= 45:
        break
    print("⚠️ 범위를 벗어났습니다. 다시 입력하세요.")
print(f"기록된 체온: {temp}℃")
```

**최대 3번까지만 묻기**: 시도 횟수(`tries`)와 성공 여부(`success`)를 함께 기억한다.

```python
tries = 0
success = False
while tries < 3:
    sbp = int(input("수축기 혈압: "))
    tries += 1
    if 50 <= sbp <= 250:
        success = True
        break
    print(f"⚠️ 잘못된 값입니다. ({tries}/3)")

if success:
    print(f"기록된 혈압: {sbp}")
else:
    print("직원에게 문의하세요.")       # 3번 모두 틀렸을 때
```

> 💡 체온 365처럼 잘못된 값을 입력 단계에서 걸러야 한다. 이런 값이 쌓이면 나중에 AI 성능을 크게 떨어뜨린다.

---

## 2. for문

목록에서 값을 **하나씩 꺼내** 변수에 담고 블록을 실행한다. 값이 다 떨어지면 끝난다.

```python
temps = [36.5, 38.2, 37.0, 38.9]
count = 0
for temp in temps:
    if temp >= 38.0:
        count += 1
print("발열 환자 수:", count)           # 2
```

- while과 달리 `i = 0`, `i += 1`, `temps[i]`가 필요 없고 무한 루프 걱정도 없다.
- 이름 관습: 목록은 복수형(`temps`), 꺼낸 값은 단수형(`temp`).
- `break`, `continue`는 while과 똑같이 동작한다.

### 누적 패턴 4가지
```python
values = [72, 88, 105, 64, 120]
total = 0                              # ① 합계: 0에서 시작
tachy = 0                              # ② 개수: 0에서 시작
highest = values[0]                    # ③ 최댓값: 첫 값에서 시작
doubled = []                           # ④ 모으기: 빈 리스트에서 시작

for v in values:
    total += v
    if v > 100:
        tachy += 1
    if v > highest:
        highest = v
    doubled.append(v * 2)

print(total, tachy, highest)           # 449 2 120
print(doubled)                         # [144, 176, 210, 128, 240]
```

> ⚠️ 시작값(`total = 0`, `doubled = []`)은 for문 **위에** 쓴다. 안에 쓰면 반복할 때마다 초기화된다.

> 💡 ①과 ③은 `sum(values)`, `max(values)`로도 되지만, 내장함수로 바로 안 되는 문제를 풀 때 이 패턴이 필요하다.

### 이터러블: for문에 넣을 수 있는 객체
| 타입 | 꺼내면 나오는 것 | 순서 |
|---|---|---|
| `list`, `tuple` | 요소 하나씩 | ✅ |
| `str` | 글자 하나씩 | ✅ |
| `dict` | **키** 하나씩 | ✅ 넣은 순서 |
| `set` | 요소 하나씩 | ❌ |

`range()`, `enumerate()`, `zip()`의 결과, 제너레이터, 파일 객체도 이터러블이다. 숫자(`int`, `float`)와 `bool`은 아니다.

```python
for name, temp in [("철수", 38.2), ("영희", 36.9)]:    # 튜플은 바로 언패킹
    print(f"{name}님의 체온: {temp}℃")

patient = {"name": "김철수", "age": 45}
for key, value in patient.items():                    # 키와 값을 함께
    print(f"{key}: {value}")

for t in "Hello":
    print(t, end=" ")                                 # 줄을 바꾸지 않고 출력: H e l l o
```

### `range()`: 숫자로 반복하기
**끝 숫자는 포함하지 않는다.**

| 사용법 | 만들어지는 숫자 |
|---|---|
| `range(5)` | 0, 1, 2, 3, 4 |
| `range(1, 6)` | 1, 2, 3, 4, 5 |
| `range(0, 24, 6)` | 0, 6, 12, 18 |
| `range(10, 0, -2)` | 10, 8, 6, 4, 2 |

```python
for hour in range(6, 24, 6):
    print(f"{hour:02d}:00 투약")        # 06:00, 12:00, 18:00
```

### `enumerate()`와 `zip()`
| 함수 | 하는 일 |
|---|---|
| `enumerate(a, start=1)` | 번호와 값을 함께 꺼낸다. `start`를 안 쓰면 0번부터 |
| `zip(a, b)` | 여러 목록에서 같은 위치의 값끼리 짝지어 꺼낸다 |

```python
names = ["김철수", "이영희", "박민수"]
temps = [38.2, 36.9, 37.8]

for no, name in enumerate(names, start=1):
    print(f"대기 {no}번: {name}")       # 대기 1번: 김철수 ...

for name, temp in zip(names, temps):
    print(f"{name}: {temp}℃")          # 김철수: 38.2℃ ...

print(list(zip(names, temps)))         # 그냥 출력하면 내용이 안 보여서 list()로 바꿈
```

### 중첩 for문
바깥 for가 **한 번** 도는 동안 안쪽 for는 **처음부터 끝까지** 돈다. 전체 반복 횟수 = 바깥 × 안쪽.

```python
for day in range(1, 3):                       # 바깥 2번
    for meal in ["아침", "점심", "저녁"]:      # 안쪽 3번
        print(f"{day}일차 {meal} 약 복용")     # 모두 6번 출력
```

> 🎯 **영상 AI에서는**: 흑백 영상은 중첩 리스트다. 바깥 for로 행을, 안쪽 for로 픽셀을 꺼낸다.

```python
image = [
    [10, 20, 30],
    [40, 200, 50],
    [60, 70, 80],
]
total = 0
for row in image:
    for pixel in row:
        total += pixel
print("밝기 합계:", total)              # 560
```

---

## 3. 컴프리헨션

for문으로 리스트를 만드는 과정을 한 줄로 줄여 쓴다. 형태: `[담을 값 for 변수 in 목록 if 조건]`

```python
temps = [36.5, 38.2, 37.0, 38.9, 36.8, 39.1]
fevers = [temp for temp in temps if temp >= 38.0]
print(fevers)                          # [38.2, 38.9, 39.1]
```

| 하고 싶은 일 | 형태 |
|---|---|
| 모든 값을 변환 | `[x * 2 for x in a]` |
| 조건에 맞는 값만 | `[x for x in a if x > 0]` |
| 조건에 맞는 값만 변환 | `[x * 2 for x in a if x > 0]` |
| 조건에 따라 다르게 변환 | `[x if x > 0 else 0 for x in a]` |
| 문자열 정리 | `[s.strip().lower() for s in names]` |

> ⚠️ **골라낼 때**는 `if`를 맨 뒤에, **`else`까지 써서 바꿀 때**는 `for` 앞에 쓴다.

> 🎯 **영상 AI에서는**: 폴더에서 영상 파일만 골라낼 때 자주 쓴다.

```python
files = ["image001.dcm", "notes.txt", "image002.dcm", "label.csv"]
dicom_files = [f for f in files if f.endswith(".dcm")]
print(dicom_files)                     # ['image001.dcm', 'image002.dcm']
```

### 괄호에 따라 달라지는 결과
| 종류 | 형태 | 특징 |
|---|---|---|
| 리스트 | `[식 for x in a]` | 순서 유지, 중복 허용 |
| 집합 | `{식 for x in a}` | 중복 자동 제거, 순서 없음 |
| 딕셔너리 | `{키: 값 for x in a}` | 콜론 `:`이 있으면 딕셔너리 |
| 제너레이터 | `(식 for x in a)` | **튜플이 아님** |

```python
names = ["김철수", "이영희", "박민수"]
temps = [38.2, 36.9, 37.8]
temp_dict = {name: temp for name, temp in zip(names, temps)}
fever_dict = {name: temp for name, temp in temp_dict.items() if temp >= 38.0}
print(fever_dict)                      # {'김철수': 38.2}
```

**제너레이터**는 값을 필요할 때마다 하나씩 만들어 메모리를 아낀다. 한 번 꺼낸 값은 다시 꺼낼 수 없다.

```python
gen = (x * 2 for x in [1, 2, 3])
for v in gen:
    print(v, end=" ")                  # 2 4 6
print(list(gen))                       # []  이미 다 꺼내서 비어 있음
```

### Pythonic 코드
파이썬의 문법과 기능을 살려 **읽기 쉽게** 쓴 코드. 컴프리헨션, `enumerate()`, `zip()`이 대표적이다. 핵심은 "짧게"가 아니므로, 한 줄이 너무 길어지면 일반 for문을 쓴다.

---

## 4. while과 for 고르기

| | `for` | `while` |
|---|---|---|
| 언제 쓰나 | 반복 횟수나 대상이 **정해져 있을 때** | 언제 끝날지 **모를 때** |
| 예 | 환자 명단 전체, 모든 픽셀, 10회 반복 | 올바른 값이 입력될 때까지 |
| 무한 루프 위험 | 거의 없음 | 있음 (변화 코드를 빠뜨리면) |

---

## 자주 만나는 에러와 실수

✍️ 표시는 오늘 실습에서 직접 겪은 것이다.

| 에러 / 증상 | 원인 | 해결 |
|---|---|---|
| ✍️ `TypeError: '>=' not supported between instances of 'list' and 'float'` | `if temps >= 37.5`처럼 리스트 전체를 비교함 | 꺼낸 값 `temp`로 비교 |
| ✍️ `SyntaxError: invalid syntax` (컴프리헨션) | `[for file in files ...]`처럼 담을 값을 빠뜨림 | `[file for file in files ...]` |
| ✍️ `SyntaxError: ... Perhaps you forgot a comma?` | `sbpfor`처럼 띄어쓰기를 빠뜨림 | `sbp for` |
| ✍️ "발사"가 숫자마다 출력됨 | `print("발사")`가 while 안에 들여쓰기 됨 | `Shift + Tab`으로 `while`과 줄 맞추기 |
| ✍️ 셀이 끝나지 않고 시간만 흐름 | `input()`이 값을 기다리는 중 | VS Code 위쪽 입력창에 값을 넣고 Enter |
| 반복이 끝나지 않음 | `i += 1`을 빠뜨리거나 `continue` 아래에 씀 | `continue`보다 위에 쓰기 |
| `TypeError: 'int' object is not iterable` | `for i in 5:` | `for i in range(5):` |
| 결과 리스트에 마지막 값만 남음 | 빈 리스트를 for문 안에서 만듦 | for문 위로 옮기기 |

---

## 한눈에 정리

| 주제 | 핵심 |
|---|---|
| `while` | 조건이 참인 동안 반복. 시작값·조건·변화 3요소 |
| `break` / `continue` | 반복을 즉시 끝냄 / 이번 회차만 건너뜀 |
| `while True` + `break` | 일부러 쓰는 무한 루프. 올바른 값을 받을 때까지 묻기 |
| `for` | `for 값 in 목록:` 하나씩 꺼내 반복 |
| 이터러블 | `for ... in` 뒤에 올 수 있는 객체. 숫자는 ❌ |
| `range()` | `range(시작, 끝, 간격)`. 끝은 미포함 |
| 누적 패턴 | 합계, 개수, 최댓값, 리스트에 모으기 |
| `enumerate()` / `zip()` | 번호와 값을 함께 / 여러 목록을 짝지어 |
| 중첩 for | 바깥 한 번마다 안쪽 전체가 반복 |
| 컴프리헨션 | `[식 for x in a if 조건]`. `{}`는 집합·딕셔너리, `()`는 제너레이터 |
