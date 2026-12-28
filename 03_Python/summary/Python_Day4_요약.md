# Python Day 4 · Python 조건문 (불리언·자료형 정리·if문) — 요약

> 수업자료: `Python Day 4 · Python 조건문.pdf` (44쪽)

---

## 1. 불리언 (`bool`)

`True`(참)와 `False`(거짓) 두 값만 있는 자료형. **첫 글자는 반드시 대문자**다. (`true`, `TRUE`는 ❌)

### 비교 연산자
결과는 항상 `True` 또는 `False`다.

| 연산자 | 뜻 | 예시 | 결과 |
|---|---|---|---|
| `==` | 같다 | `38.2 == 38.2` | `True` |
| `!=` | 다르다 | `"A+" != "O+"` | `True` |
| `>` | 크다 (초과) | `38.2 > 38.0` | `True` |
| `<` | 작다 (미만) | `90 < 60` | `False` |
| `>=` | 크거나 같다 (이상) | `140 >= 140` | `True` |
| `<=` | 작거나 같다 (이하) | `95 <= 94` | `False` |

```python
temp = 38.2
has_fever = temp >= 38.0       # 비교 결과를 변수에 바로 저장 → True

hb = 13.5
print(12.0 <= hb <= 16.0)      # True  범위 비교를 한 번에
```

### 논리 연산자
| 연산자 | 뜻 | `True`가 되는 경우 |
|---|---|---|
| `A and B` | 그리고 | 둘 다 참일 때 |
| `A or B` | 또는 | 하나라도 참일 때 |
| `not A` | 아니다 | A가 거짓일 때 (참·거짓을 뒤집음) |

```python
temp = 38.5
age = 70
print(temp >= 38.0 and age > 65)    # True and True → True
print(temp > 39 or age > 65)        # False or True → True
print(not temp >= 38.0)             # not True → False
```

> 💡 **비교 연산자가 논리 연산자보다 먼저** 계산된다.

### `True`는 1, `False`는 0
만족한 기준이 몇 개인지 셀 때 유용하다.

```python
print(True + True + False)               # 2
print(sum([True, False, True, True]))    # 3

temp, age, hb = 38.5, 70, 13.5
count = (temp >= 38.0) + (age > 65) + (hb < 12.0)    # 1 + 1 + 0 = 2
```

> ⚠️ 비교식을 더할 때는 각각 괄호로 감싸야 비교가 먼저 계산된다.

### Truthy와 Falsy
`bool(값)`으로 확인할 수 있다. **비어 있거나 0이면 거짓**, 나머지는 모두 참이다.

| 구분 | 값 |
|---|---|
| Falsy (거짓처럼 동작) | `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`, `None` |
| Truthy (참처럼 동작) | 그 밖의 모든 값: `1`, `-1`, `"abc"`, `[0]`, `"[ ]"` 등 |

---

## 2. 자료형 정리

| 자료형 | 만드는 법 | 순서 | 내부 값 변경 | 중복 | 꺼내기 | 의료 데이터 예 |
|---|---|---|---|---|---|---|
| `int` | `30` | - | - | - | - | 나이, 맥박, 통증 점수 |
| `float` | `36.8` | - | - | - | - | 체온, AI 예측 확률 |
| `str` | `"abc"` | ✅ | ❌ | ✅ | `s[0]` | 이름, 진단명, 파일명 |
| `list` | `[1, 2]` | ✅ | ✅ | ✅ | `a[0]` | 활력징후 기록, 환자 목록 |
| `tuple` | `(1, 2)` | ✅ | ❌ | ✅ | `t[0]` | 정상 범위, 영상 shape |
| `dict` | `{"a": 1}` | ✅ | ✅ | 키 ❌ | `d["a"]` | 환자 정보, 클래스 이름 |
| `set` | `{1, 2}` | ❌ | ✅ | ❌ | 불가 | 증상 종류, 알레르기 목록 |
| `bool` | `True` | - | - | - | - | 양성/음성, 기준 만족 여부 |

### 객체 복사하기
가변 객체(`list`, `dict`, `set`)를 `=`로 넣으면 **복사가 아니라 같은 객체에 이름이 하나 더 붙는다.** 불변 객체는 원본이 바뀔 걱정이 없어 복사가 필요 없다.

```python
original = ["A", "B", "C"]
backup = original            # ❌ 같은 리스트
backup.append("D")
print(original)              # ['A', 'B', 'C', 'D']  원본도 바뀜!

original = ["A", "B", "C"]
backup = original.copy()     # ✅ 새 리스트
backup.append("D")
print(original)              # ['A', 'B', 'C']  원본 안전
```

### 얕은 복사와 깊은 복사
| | 얕은 복사 `a.copy()` | 깊은 복사 `copy.deepcopy(a)` |
|---|---|---|
| 새로 만드는 것 | 바깥 그릇만 | 안쪽 리스트·딕셔너리까지 모두 |
| 언제 쓰나 | 한 겹짜리 데이터 | 여러 겹으로 된 데이터 (중첩 리스트 등) |

```python
import copy

ward = [["김철수", 45], ["이영희", 32]]
shallow = ward.copy()
shallow[0][1] = 46
print(ward[0])               # ['김철수', 46]  안쪽은 함께 쓰므로 원본도 바뀜

deep = copy.deepcopy(ward)
deep[1][1] = 33
print(ward[1])               # ['이영희', 32]  원본 안전
```

> 🎯 **영상 AI에서는**: 전처리(밝기 조정, 자르기)를 하다 원본이 망가지지 않도록 `image.copy()`로 복사본을 만들어 작업한다.

---

## 3. if문

**제어문**은 실행할 코드를 고르거나 반복하게 만드는 문장이다. `if`는 조건문, `while`과 `for`는 반복문이다.

### 기본 구조
```python
temp = 38.4
if temp >= 38.0:
    print("발열이 있습니다.")            # 조건이 참일 때만 실행
    print("해열제 투여를 고려하세요.")
print("측정 완료")                      # if와 상관없이 항상 실행
```

1. `if` 뒤에 조건을 쓴다.
2. 줄 끝에 콜론 `:`을 붙인다.
3. 참일 때 실행할 코드는 **스페이스 4칸** 들여쓴다. 들여쓰기 = 그 `if`에 소속된 코드.

### 값을 그대로 조건으로 쓰기
```python
symptoms = ["기침", "발열"]
if symptoms:                 # if symptoms != []: 와 같은 뜻
    print("증상 있음:", symptoms)

memo = ""
if memo:                     # 빈 문자열은 거짓 → 건너뜀
    print("전달사항:", memo)
```

### `if-else`: 두 갈래
```python
glucose = 135
if glucose >= 126:
    result = "당뇨병 의심"
else:                        # else 뒤에는 조건을 쓰지 않는다
    result = "당뇨병 기준 미만"
```

기본값을 먼저 정해 두면 `else` 없이도 같은 결과를 만들 수 있다.

```python
message = "정상"
if temp >= 38.0:
    message = "발열"
```

### `if-elif-else`: 세 갈래 이상
**위에서부터 확인하다가 처음으로 참인 곳 하나만** 실행하고 끝난다. 아래 조건은 확인하지 않는다.

```python
glucose = 110
if glucose >= 126:
    result = "당뇨병 의심"
elif glucose >= 100:         # 여기 왔다면 이미 126 미만 → < 126은 안 써도 됨
    result = "공복혈당장애"
else:
    result = "정상"
print(result)                # 공복혈당장애
```

> ⚠️ **조건의 순서가 결과를 바꾼다.** `>=`로 나눌 때는 높은 기준부터 쓴다. `glucose >= 100`을 먼저 쓰면 135도 "공복혈당장애"가 된다.

### `if` 여러 개와 `if-elif`
| | `if` 여러 개 | `if-elif` |
|---|---|---|
| 검사 방식 | 각각 따로 검사 | 하나만 선택 |
| `score = 95`, 기준 90 / 80 / 70 | A, B, C 모두 출력 | A만 출력 |
| 언제 쓰나 | 조건마다 따로 확인할 때 | 하나만 골라야 할 때 |

### 조건 조합하기
```python
age = 52
has_diabetes = True
fasting = False              # 공복 여부

if age >= 65 or has_diabetes:
    print("독감 예방접종 권고")
if not fasting:
    print("공복이 아님 → 혈당 재검")
```

### 중첩 if
`if` 블록 안에 또 `if`를 넣는 것. 어떤 조건이 참일 때 그 안에서 추가로 확인할 때 쓴다.

```python
temp = 38.5
age_months = 2
if temp >= 38.0:
    if age_months < 3:
        action = "생후 3개월 미만 발열 → 응급"
    else:
        action = "해열제 투여 후 경과 관찰"
else:
    action = "정상 체온"
```

중첩이 깊으면 읽기 어려우므로 `and`로 합칠 수 있으면 합친다. 단, `and`를 쓴 `if` 하나만으로는 둘 다 참인 경우만 처리되므로, 나머지는 `elif`와 `else`로 이어 준다.

```python
if temp >= 38.0 and age_months < 3:
    action = "생후 3개월 미만 발열 → 응급"
elif temp >= 38.0:
    action = "해열제 투여 후 경과 관찰"
else:
    action = "정상 체온"
```

### `in`, `not in`
```python
red_flags = ["흉통", "호흡곤란", "의식저하", "편측마비"]
complaint = "흉통"
if complaint in red_flags:             # 목록에 있으면
    triage = "긴급"
else:
    triage = "일반"

measured_items = {"체온", "혈압"}
item = "맥박"
if item not in measured_items:         # 목록에 없으면
    print(f"{item} 측정이 필요합니다.")
```

> ⚠️ `if complaint == "흉통" or "호흡곤란":`은 **항상 참**이다. `"호흡곤란"`이 빈 문자열이 아니라 참으로 동작하기 때문이다. `or` 양쪽에 완성된 조건을 쓰거나 `in ["흉통", "호흡곤란"]`을 쓴다.

### 조건부 표현식 (한 줄 if)
`값1 if 조건 else 값2`: 조건이 참이면 값1, 거짓이면 값2.

```python
temp = 38.2
status = "발열" if temp >= 38.0 else "정상"    # 발열
```

> 🎯 **영상 AI에서는**: AI는 확률을 내놓고, 어디부터 "의심"으로 볼지는 **기준값(threshold)** 이 정한다. 기준값을 낮추면 놓치는 환자는 줄지만, 정상인데 "의심"으로 판정되는 경우가 늘어난다.

```python
pneumonia_prob = 0.42
threshold = 0.5
print("폐렴 의심" if pneumonia_prob >= threshold else "정상")    # 정상
threshold = 0.4
print("폐렴 의심" if pneumonia_prob >= threshold else "정상")    # 폐렴 의심
```

---

## 자주 만나는 에러와 실수

✍️ 표시는 오늘 실습에서 직접 겪은 것이다.

| 에러 / 증상 | 원인 | 해결 |
|---|---|---|
| ✍️ `SyntaxError: invalid syntax` (`else`) | `else`를 `if` 안쪽으로 들여씀 | `if`와 `else`의 줄 맞추기 |
| ✍️ `SyntaxError: invalid syntax` (`not`) | `and not` 뒤에서 줄이 바뀜 | 한 줄로 이어 쓰기 |
| ✍️ `IndentationError: unindent does not match...` | `print` 앞에 공백 한 칸이 남음 | 맨 왼쪽에 붙이기 |
| ✍️ 문자열에 따옴표 빠뜨림 | `warning = 경고 없음` | `"경고 없음"` |
| ✍️ 의식이 있는데 1등급으로 판정됨 | "의식 없음" 조건에 `not`을 빠뜨림 | `if not patients["conscious"]` |
| `SyntaxError: expected ':'` | 줄 끝에 콜론이 없음 | `if 조건:` |
| `IndentationError: expected an indented block` | `if` 다음 줄을 들여쓰지 않음 | 스페이스 4칸 |
| `IndentationError: unexpected indent` | 같은 블록인데 칸 수가 다름 | 모두 4칸으로 통일 |
| `SyntaxError` | 조건에 `=`를 씀 | 비교는 `==` |

---

## 실행 결과 예측 문제

| 문제 | 정답 | 이유 |
|---|---|---|
| `temp = 37.8`, `if temp >= 38.0:` 안에서 "발열" 출력, 밖에서 "끝" 출력 | `끝` | 조건이 거짓이라 블록을 건너뜀 |
| `glucose = 126`, `if glucose >= 126:` / `elif glucose >= 100:` | `당뇨병 의심` | "이상"은 같은 값도 포함하고, 첫 조건에서 멈춤 |
| `score = 75`, `if score >= 70:` "C 이상" / `if score >= 80:` "B 이상" | `C 이상` | `if` 2개를 각각 검사하고 첫 번째만 참 |
| `items = []`, `"있음" if items else "없음"` | `없음` | 빈 리스트는 거짓 |

---

## 한눈에 정리

| 주제 | 핵심 |
|---|---|
| 불리언 | `True` / `False`. 비교 `==` `!=` `>` `<` `>=` `<=`, 논리 `and` `or` `not` |
| 참 / 거짓 | `0`, `""`, `[]`, `{}`, `None`은 거짓. `True + True == 2` |
| 복사 | `b = a`는 같은 객체. 가변 객체는 `a.copy()`, 여러 겹이면 `copy.deepcopy(a)` |
| `if` | `if 조건:` + 콜론 + 스페이스 4칸 들여쓰기 |
| `if-else` | 두 갈래. `else` 뒤에는 조건을 쓰지 않음 |
| `if-elif-else` | 여러 갈래. 처음으로 참인 하나만 실행하므로 순서가 중요 |
| `in`, `not in` | 목록에 들어 있는지로 판단 |
| 한 줄 if | `값1 if 조건 else 값2` |
