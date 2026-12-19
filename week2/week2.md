# 2주차 과제 — 지구 · 달 · ISS 변환 설계

## 공통 기준과 조사 자료

거리 단위는 **지구 평균 반지름 = 1**로 정했다. km를 직접 사용하면 지구–달 거리와 ISS 크기의 자릿수 차이가 커지고, 모든 장면을 한 화면에 맞추기도 어렵다. 지구 반지름 단위로 바꾸면 지구 반지름은 1, 달까지 거리는 약 60.3, ISS 궤도 반지름은 약 1.063이 되어 비율을 쉽게 비교할 수 있다.

| 대상 | 사용한 값 | 계산 또는 설명 |
|---|---:|---|
| 지구 반지름 | 6,371 km = 1 | 주차 강의의 검산 표 값 |
| 달 반지름 | 1,737 km = 0.273 | 1,737 / 6,371 |
| 지구–달 평균 거리 | 384,400 km = 60.3 | 384,400 / 6,371 |
| ISS 고도 | 약 400 km | 원 궤도로 단순화 |
| ISS 궤도 반지름 | 약 6,771 km = 1.063 | (6,371 + 400) / 6,371 |
| ISS 궤도 경사 | 약 51.6° | 궤도면 기울기 |
| ISS 실제 길이 | 약 109 m | 길이/지구 반지름 = 109 / 6,371,000 ≈ 0.0000171 |
| ISS 등가 구 반지름 | 약 54.5 m = 0.00000855 | 109 m 길이를 구 지름으로 나타낼 때 |
| 달 공전 주기 | 약 27.3일 | 회전 속도 계산 |
| ISS 공전 주기 | 약 90분 = 1.5시간 | 회전 속도 계산 |

자료: [2주차 강의 — 축척 검산 표](https://cg.catholic.ac.kr/~mgchoi/CG/weeks/week02/), [NASA Moon Facts](https://science.nasa.gov/moon/facts/) (달 반지름·평균 거리·동주기 자전), [NASA ISS Station Facts](https://www.nasa.gov/international-space-station/space-station-facts-and-figures/) (약 90분 공전·109 m 길이), [satellitemap.space](https://satellitemap.space/) (궤도 경사 확인). 강의의 수치와 NASA의 근삿값은 반올림 차이가 있으므로 이 보고서는 강의 검산 표의 지구·달 기준값을 사용한다.

Task 1·2의 달과 ISS 공전은 이전 보고서에서 입력했던 `Rz(100*t)`를 유지해 화면에서 움직임을 관찰하기 쉽도록 했다. `t`는 초당 0.5씩 증가하고 3.6에서 되감기므로, 두 물체는 약 7.2초마다 한 바퀴 돈다. 이것은 실제 공전 주기의 재현이 아니라 수업 시연을 위한 가속 애니메이션이다. 궤도 반지름과 경사는 별도로 실제 비율에 맞췄다.

## Task 1 — 천체 간 거리 비율 유지하기

**축 범위:** x, y, z 모두 ±70 지구 반지름. 달의 중심이 원점에서 60.3이고 반지름이 0.273이므로 바깥 가장자리는 60.573이다. 70은 여기에 약 15% 여유를 둔다. 기본 카메라는 지구와 달 궤도 사이를 향해 두 천체의 큰 거리 차이를 한 화면에서 비교하도록 했다. 달은 실제 축척 때문에 작게 보인다.

**설정 JSON**

```json
{
  "range": { "x": "70", "y": "70", "z": "70" },
  "objects": [
    {
      "id": "earth", "name": "지구", "color": [0.35, 0.6, 0.95],
      "steps": [{ "type": "Su", "args": ["1"] }]
    },
    {
      "id": "moon", "name": "달", "color": [0.78, 0.78, 0.82],
      "steps": [
        { "type": "Rz", "args": ["100*t"] },
        { "type": "T", "args": ["60.3", "0", "0"] },
        { "type": "Rz", "args": ["180"] },
        { "type": "Su", "args": ["0.273"] }
      ]
    },
    {
      "id": "sat", "name": "인공위성", "color": [0.95, 0.72, 0.35],
      "steps": [
        { "type": "Rx", "args": ["-51.63"] },
        { "type": "Rz", "args": ["100*t"] },
        { "type": "T", "args": ["1.063", "0", "0"] },
        { "type": "Su", "args": ["100/6371"] },
        { "type": "Ry", "args": ["180"] }
      ]
    }
  ]
}
```

지구 반지름은 1, 달 중심까지 거리는 60.3, ISS 궤도 반지름은 1.063으로 두었다. 천체 간 거리 비율은 유지했지만 실제 ISS 길이(약 109 m)는 이 축척에서 보이지 않는다. 기존 모형 스케일 `100/6371`은 **반지름 100 km**를 지구 반지름 단위로 환산한 값(약 0.0157)이다. Task 2에서는 장면 전체 배율 0.0165도 적용되므로 화면 좌표계의 구 반지름은 약 1.65 km에 해당한다. 이는 관찰용 확대 모형이며 실제 ISS 크기 비율이 아니다. 실제 길이 109 m를 구의 지름에 대응시키면 구 반지름 비율은 `54.5/6,371,000 ≈ 0.00000855`이다. **변환 행렬로 로컬 +X 방향을 계산해 보니 기존 `Ry(90)`은 궤도 안쪽을 향하지 않았다.** 이를 `Ry(180)`으로 바꾸어 local +X가 궤도면을 기울인 뒤 지구 중심 방향을 향하도록 했다. `Rx(-51.63)`은 궤도면을 기울이고, 달에는 공전과 같은 각도의 자전을 적용해 지구를 향하는 면을 유지한다.

- [Task 1 변환 설정 열기](https://cg.catholic.ac.kr/~mgchoi/CG/demos/d02-transform-lab.html?d=eyJyYW5nZSI6eyJ4IjoiNzAiLCJ5IjoiNzAiLCJ6IjoiNzAifSwib2JqZWN0cyI6W3siaWQiOiJlYXJ0aCIsIm5hbWUiOiLsp4DqtawiLCJjb2xvciI6WzAuMzUsMC42LDAuOTVdLCJzdGVwcyI6W3sidHlwZSI6IlN1IiwiYXJncyI6WyIxIl19XX0seyJpZCI6Im1vb24iLCJuYW1lIjoi64usIiwiY29sb3IiOlswLjc4LDAuNzgsMC44Ml0sInN0ZXBzIjpbeyJ0eXBlIjoiUnoiLCJhcmdzIjpbIjEwMCp0Il19LHsidHlwZSI6IlQiLCJhcmdzIjpbIjYwLjMiLCIwIiwiMCJdfSx7InR5cGUiOiJSeiIsImFyZ3MiOlsiMTgwIl19LHsidHlwZSI6IlN1IiwiYXJncyI6WyIwLjI3MyJdfV19LHsiaWQiOiJzYXQiLCJuYW1lIjoi7J246rO17JyE7ISxIiwiY29sb3IiOlswLjk1LDAuNzIsMC4zNV0sInN0ZXBzIjpbeyJ0eXBlIjoiUngiLCJhcmdzIjpbIi01MS42MyJdfSx7InR5cGUiOiJSeiIsImFyZ3MiOlsiMTAwKnQiXX0seyJ0eXBlIjoiVCIsImFyZ3MiOlsiMS4wNjMiLCIwIiwiMCJdfSx7InR5cGUiOiJTdSIsImFyZ3MiOlsiMTAwLzYzNzEiXX0seyJ0eXBlIjoiUnkiLCJhcmdzIjpbIjE4MCJdfV19XX0%3D)

**순서 바꾸기 질문**

1. 달의 핵심 사슬 `Rz(θ) · T(60.3) · S(0.273)`에서 `T`를 `Rz` 앞으로 옮겨 `T · Rz · S`로 만들면 달 중심은 원점 기준으로 돌지 않고 반지름 60.3 위치에 고정된다. 회전은 이동 뒤의 로컬 모양에만 적용되어 제자리 자전처럼 보인다.
2. `S`를 맨 앞으로 옮기면 `S · Rz · T`가 되어 이동도 0.273배 된다. 달 중심의 궤도 반지름이 60.3에서 약 16.46으로 줄어든다.
3. 세 행렬의 여섯 순열 중 실제 반지름과 크기를 모두 유지하며 공전시키는 것은 **`Rz · T · S` 한 가지**다. 회전은 이동의 왼쪽에 있어 이동된 중심을 원점 둘레로 돌리고, 크기는 이동의 오른쪽에 있어 물체 자체에만 적용된다.

**Task 1 질문**

- **단위와 이유:** 지구 반지름을 1로 했다. 천체 간 거리 비율을 유지하면서 수치 규모를 다루기 쉽고, 지구·달·ISS 위치를 한 기준에서 비교할 수 있다.
- **숫자가 크거나 작아서 생긴 문제:** 원점에서 달까지 60.3인 반면 ISS의 실제 길이는 지구 반지름의 약 `0.0000171`이다. 실제 길이를 구 지름으로 나타낼 때 반지름 비율은 약 `0.00000855`다. Task 1·2의 100 km 모형은 이 실제 비율보다 훨씬 크며, 실제 ISS 크기 표현은 아니다.
- **지구를 향하게 한 단계:** 달은 공전 회전과 반대 방향 `Rz(180)`을 함께 적용해 같은 면이 지구를 향하도록 한다. ISS의 `Ry(180)`은 로컬 +X를 지구 방향으로 정렬한 뒤 궤도 회전·기울기를 적용한다.

![Task 1 실제 축척 장면](images/task1.png)

## Task 2 — NDC 범위에 맞추기

축 범위는 x, y, z 모두 ±1이다. 가장 먼 점인 달 바깥쪽까지는 `60.3 + 0.273 = 60.573`이므로 공통 배율은 `s = 1 / 60.573 ≈ 0.01651`이다. 여유를 두어 `0.0165`를 선택했다. 이 스케일을 모든 물체의 사슬에서 **맨 왼쪽**에 놓았다. 그래야 물체 크기뿐 아니라 지구에서 떨어진 거리까지 함께 줄어든다.

**설정 JSON**

```json
{
  "range": { "x": "1", "y": "1", "z": "1" },
  "objects": [
    {
      "id": "earth", "name": "지구", "color": [0.35, 0.6, 0.95],
      "steps": [
        { "type": "Su", "args": ["0.0165"] },
        { "type": "Su", "args": ["1"] }
      ]
    },
    {
      "id": "moon", "name": "달", "color": [0.78, 0.78, 0.82],
      "steps": [
        { "type": "Su", "args": ["0.0165"] },
        { "type": "Rz", "args": ["100*t"] },
        { "type": "T", "args": ["60.3", "0", "0"] },
        { "type": "Rz", "args": ["180"] },
        { "type": "Su", "args": ["0.273"] }
      ]
    },
    {
      "id": "sat", "name": "인공위성", "color": [0.95, 0.72, 0.35],
      "steps": [
        { "type": "Su", "args": ["0.0165"] },
        { "type": "Rx", "args": ["-51.63"] },
        { "type": "Rz", "args": ["100*t"] },
        { "type": "T", "args": ["1.063", "0", "0"] },
        { "type": "Su", "args": ["100/6371"] },
        { "type": "Ry", "args": ["180"] }
      ]
    }
  ]
}
```

- [Task 2 변환 설정 열기](https://cg.catholic.ac.kr/~mgchoi/CG/demos/d02-transform-lab.html?d=eyJyYW5nZSI6eyJ4IjoiMSIsInkiOiIxIiwieiI6IjEifSwib2JqZWN0cyI6W3siaWQiOiJlYXJ0aCIsIm5hbWUiOiLsp4DqtawiLCJjb2xvciI6WzAuMzUsMC42LDAuOTVdLCJzdGVwcyI6W3sidHlwZSI6IlN1IiwiYXJncyI6WyIwLjAxNjUiXX0seyJ0eXBlIjoiU3UiLCJhcmdzIjpbIjEiXX1dfSx7ImlkIjoibW9vbiIsIm5hbWUiOiLri6wiLCJjb2xvciI6WzAuNzgsMC43OCwwLjgyXSwic3RlcHMiOlt7InR5cGUiOiJTdSIsImFyZ3MiOlsiMC4wMTY1Il19LHsidHlwZSI6IlJ6IiwiYXJncyI6WyIxMDAqdCJdfSx7InR5cGUiOiJUIiwiYXJncyI6WyI2MC4zIiwiMCIsIjAiXX0seyJ0eXBlIjoiUnoiLCJhcmdzIjpbIjE4MCJdfSx7InR5cGUiOiJTdSIsImFyZ3MiOlsiMC4yNzMiXX1dfSx7ImlkIjoic2F0IiwibmFtZSI6IuyduOqzteychOyEsSIsImNvbG9yIjpbMC45NSwwLjcyLDAuMzVdLCJzdGVwcyI6W3sidHlwZSI6IlN1IiwiYXJncyI6WyIwLjAxNjUiXX0seyJ0eXBlIjoiUngiLCJhcmdzIjpbIi01MS42MyJdfSx7InR5cGUiOiJSeiIsImFyZ3MiOlsiMTAwKnQiXX0seyJ0eXBlIjoiVCIsImFyZ3MiOlsiMS4wNjMiLCIwIiwiMCJdfSx7InR5cGUiOiJTdSIsImFyZ3MiOlsiMTAwLzYzNzEiXX0seyJ0eXBlIjoiUnkiLCJhcmdzIjpbIjE4MCJdfV19XX0%3D)

- **배율을 맨 앞에 둔 이유:** `S · R · T · …`는 오른쪽부터 계산하므로 마지막에 장면 전체를 축소한다. 맨 뒤에 두면 위치는 줄지 않고 물체 크기만 작아져 달이 계속 화면 밖에 남는다.
- **공통 배율을 쓴 이유:** 물체마다 다른 전역 배율을 쓰면 거리와 크기의 상대 비율이 달라진다. 같은 배율로 장면 전체를 줄여야 실제 비율이 유지된다.
- **화면에서 보이는 모습:** 달의 궤도 크기는 공통 배율로 NDC 범위에 맞춘다. ISS는 이전 보고서의 모형 스케일을 사용하며 실제 크기보다 크게 표현한 모형이므로 확대해 확인한다. 로컬 +X 방향은 궤도면 안쪽, 즉 지구 중심을 향한다.

![Task 2 NDC 범위 장면](images/task2.png)

## Task 3 — 보는 사람을 위한 표현

실제 축척은 과학적 비교에는 적합하지만, 한 화면에서 지구와 ISS의 형태를 알아보기에는 부적합하다. 그래서 공통 장면 배율은 Task 2와 같게 유지하고, 달 크기를 과장하는 한편 ISS는 보이도록 **크기와 궤도 반지름 모두 과장**했다. 달 반지름은 지구 반지름 단위의 0.273에서 0.82로 키웠다(3배). ISS 궤도 반지름은 실제 1.063 대신 3을 사용한다. 이전 ISS 스케일 0.75에서는 태양 전지판의 양쪽 끝간 스팬이 `5.2 × 0.75 = 3.9` 지구 반지름, 즉 지구 지름의 약 1.95배로 보여 과도하게 컸다. 이를 **0.30**으로 줄여 전체 스팬을 1.56 지구 반지름(지구 지름의 78%)으로 했다. 이는 실제 ISS 크기인 구 반지름 비율 `54.5/6,371,000 ≈ 0.00000855`보다 여전히 큰 교육용 표시다. 두 전지판의 끝간 축은 로컬 +X축 방향이므로 `Rz(90)`을 적용해 공전 접선 방향을 향하게 하고, 위성 본체 축은 궤도 안쪽을 향하게 했다. 페이지 왼쪽 위에 크기·궤도 과장을 표시한다.

**설정 JSON**

```json
{
  "range": { "x": "1", "y": "1", "z": "1" },
  "objects": [
    {
      "id": "earth", "name": "지구", "color": [0.35, 0.6, 0.95],
      "steps": [
        { "type": "Su", "args": ["0.0165"] },
        { "type": "Su", "args": ["1"] }
      ]
    },
    {
      "id": "moon", "name": "달", "color": [0.78, 0.78, 0.82],
      "steps": [
        { "type": "Su", "args": ["0.0165"] },
        { "type": "Rz", "args": ["360/(27.3*24)*t"] },
        { "type": "T", "args": ["60.3", "0", "0"] },
        { "type": "Rz", "args": ["180"] },
        { "type": "Su", "args": ["0.82"] }
      ]
    },
    {
      "id": "sat", "name": "인공위성", "color": [0.95, 0.72, 0.35],
      "steps": [
        { "type": "Su", "args": ["0.0165"] },
        { "type": "Rx", "args": ["51.6"] },
        { "type": "Rz", "args": ["360/1.5*t"] },
        { "type": "T", "args": ["3", "0", "0"] },
        { "type": "Rz", "args": ["90"] },
        { "type": "Su", "args": ["0.30"] }
      ]
    }
  ]
}
```

- [Task 3 변환 설정 열기](https://cg.catholic.ac.kr/~mgchoi/CG/demos/d02-transform-lab.html?d=eyJyYW5nZSI6eyJ4IjoiMSIsInkiOiIxIiwieiI6IjEifSwib2JqZWN0cyI6W3siaWQiOiJlYXJ0aCIsIm5hbWUiOiLsp4DqtawiLCJjb2xvciI6WzAuMzUsMC42LDAuOTVdLCJzdGVwcyI6W3sidHlwZSI6IlN1IiwiYXJncyI6WyIwLjAxNjUiXX0seyJ0eXBlIjoiU3UiLCJhcmdzIjpbIjEiXX1dfSx7ImlkIjoibW9vbiIsIm5hbWUiOiLri6wiLCJjb2xvciI6WzAuNzgsMC43OCwwLjgyXSwic3RlcHMiOlt7InR5cGUiOiJTdSIsImFyZ3MiOlsiMC4wMTY1Il19LHsidHlwZSI6IlJ6IiwiYXJncyI6WyIzNjAvKDI3LjMqMjQpKnQiXX0seyJ0eXBlIjoiVCIsImFyZ3MiOlsiNjAuMyIsIjAiLCIwIl19LHsidHlwZSI6IlJ6IiwiYXJncyI6WyIxODAiXX0seyJ0eXBlIjoiU3UiLCJhcmdzIjpbIjAuODIiXX1dfSx7ImlkIjoic2F0IiwibmFtZSI6IuyduOqzteychOyEsSIsImNvbG9yIjpbMC45NSwwLjcyLDAuMzVdLCJzdGVwcyI6W3sidHlwZSI6IlN1IiwiYXJncyI6WyIwLjAxNjUiXX0seyJ0eXBlIjoiUngiLCJhcmdzIjpbIjUxLjYiXX0seyJ0eXBlIjoiUnoiLCJhcmdzIjpbIjM2MC8xLjUqdCJdfSx7InR5cGUiOiJUIiwiYXJncyI6WyIzIiwiMCIsIjAiXX0seyJ0eXBlIjoiUnoiLCJhcmdzIjpbIjkwIl19LHsidHlwZSI6IlN1IiwiYXJncyI6WyIwLjMwIl19XX1dfQ%3D%3D)

- **장점:** 달과 ISS의 형태 및 공전 움직임을 한 화면에서 알아보기 쉽다.
- **잃는 것:** 달과 ISS의 크기, ISS의 궤도 반지름이 실제 비율과 다르다. 천체 크기나 ISS의 지구 표면 위 고도를 비교하는 용도로는 쓸 수 없다.

![Task 3 ISS 상세 보기 — 축소된 태양 전지판이 궤도 접선 방향을 향함](images/task3.png)

## 실행 파일과 최종 점검

- [Task 1 실행하기](https://kimjte3413-boop.github.io/CG-2026-solarsystem/week2/task1.html)
- [Task 2 실행하기](https://kimjte3413-boop.github.io/CG-2026-solarsystem/week2/task2.html)
- [Task 3 실행하기](https://kimjte3413-boop.github.io/CG-2026-solarsystem/week2/task3.html)

이 파일들은 주차 실습 도구가 내보내는 단독 WebGL 템플릿을 바탕으로 변환 설정과 카메라 범위를 맞춘 실행 페이지다. Task 3은 Task 2의 실행 템플릿에 크기 과장 안내를 추가했다. 배포 후 위 GitHub Pages 주소에서 세 파일이 실제로 열리는지 확인한다.

**GitHub Pages 배포 확인 (2026-12-19):** Task 1·2·3 실행 페이지와 `images/task1.png`, `images/task2.png`, `images/task3.png`가 모두 HTTP 200으로 응답하는 것을 확인했다. 따라서 이전의 “캡처 URL은 미배포” 안내는 더 이상 맞지 않는다. 이 확인은 보고서·실행 페이지·캡처 파일이 공개된 상태라는 뜻이며, 사이버캠퍼스 제출 여부를 뜻하지는 않는다.

아래 작업은 브라우저에서 직접 실행·검수한 뒤 완료한다.

- [x] 각 Task 페이지의 실행 화면과 애니메이션을 확인하고 캡처
- [ ] 실습 도구에서 로컬 +X 화살표를 켜고 달과 ISS가 지구를 향하는지 눈으로 확인. 변환 행렬의 방향은 네 궤도 위치에서 계산해 지구 방향과 정렬됨을 검증했지만, 이 항목의 화살표 시각 확인은 별도로 완료 처리하지 않는다.
- [x] 각 실행 화면을 캡처해 `images/task1.png`, `images/task2.png`, `images/task3.png`로 저장하고 문서에 삽입
- [x] 최신 보고서와 세 캡처 파일이 GitHub Pages에서 공개되는지 확인 (실행 페이지와 캡처 URL 모두 HTTP 200)
- [ ] 저장소 주소를 사이버캠퍼스에 제출
