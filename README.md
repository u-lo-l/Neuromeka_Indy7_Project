# JengaDomino

Neuromeka Indy7을 활용해 젠가 블록을 일정 간격으로 배치하고 마지막 블록을 밀어 도미노를 시작하는 프로젝트입니다.

## 시연 이미지

<p align="center">
  <img src="images/indy7_jenga_01.jpg" width="48%" />
  <img src="images/indy7_jenga_02.jpg" width="48%" />
</p>
## 시연 영상
[시연 영상 보기 (Google Drive)](https://drive.google.com/file/d/1AyFLS2cDjpbiYBdkUkGheMldyJzOzXks/view?usp=sharing)


## 프로젝트 개요

- 실제 로봇을 직접 티칭해 경유점을 저장하고, 저장한 점을 바탕으로 도미노 배치 경로를 생성했습니다.
- 경로의 진행 방향에 따라 Tool 자세를 조정하고, Pick, Place, Play 동작을 순차적으로 수행하도록 구성했습니다.
- Neuromeka Indy7과 Python 기반 제어 코드를 사용했습니다.

## 사용 환경

- Robot: Neuromeka Indy7
- Language: Python
- 주요 파일: `jenga_domino.py`, `make_pos_list.py`, `jenga_constants.py`

## 핵심 파라미터

```python
TOOL_ROT_OFFSET = 22.5
TOOL_PLACE_HEIGHT = 0.115
STRIDE = 0.035
PLACE_OFFSET = [0, 0, 0.15, 0, 0, 0]
```

## 동작 흐름

### 1. 경유점 티칭
- 사용자가 로봇을 원하는 위치로 이동시킨 뒤 버튼 입력을 통해 작업 좌표를 저장했습니다.
- 저장한 좌표의 z값은 `TOOL_PLACE_HEIGHT`로 보정했고, 자세는 `[0, 180, 0]`으로 정렬했습니다.

### 2. 경로 생성
- 경유점 사이를 `STRIDE` 간격으로 분할해 중간 배치점을 생성했습니다.
- 직선이 꺾이는 위치는 인접 점의 평균을 사용해 보정했습니다.

### 3. Tool 자세 설정
- Tool과 End Effector 사이의 회전 차이 `TOOL_ROT_OFFSET`를 반영했습니다.
- 경로 진행 방향과 base y축의 각도를 계산해 Joint 6 회전각을 조정했습니다.

### 4. Pick and Place
- 접근점, 목표점, 후퇴점을 분리해 블록을 집고 배치했습니다.
- 마지막 단계에서는 마지막 블록을 밀어 도미노가 시작되도록 했습니다.

## 코드 예시

### `jenga_domino.py`
```python
status_button = indy.get_di()
if status_button[0] == 1:
    temp_position = indy.get_task_pos()
    temp_position[2:6] = [TOOL_PLACE_HEIGHT, 0, 180, 0]
    point_list.append(temp_position)
```

### `make_pos_list.py`
```python
def make_line_pos_list(np_pos1, np_pos2):
    dir_vec = np_pos2 - np_pos1
    line_length = al.norm(dir_vec[0:3])
    count = int(line_length / STRIDE)
```

## 주요 파일 링크

- [jenga_domino.py](./jenga_domino.py)
- [make_pos_list.py](./make_pos_list.py)
- [jenga_constants.py](./jenga_constants.py)

## 참고

이 프로젝트는 교육 과정 중 수행한 실습 프로젝트이며, GitHub 저장소에는 당시 사용한 제어 코드와 시연 영상이 함께 포함되어 있습니다.
