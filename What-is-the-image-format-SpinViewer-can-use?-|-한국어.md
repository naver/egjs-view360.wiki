SpinViewer 는 하나의 이미지에 여러 장의 이미지를 합쳐 놓은 [Sprite](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)) 형태를 사용합니다.

## 1. 예제

다음과 같은 Sprite 이미지 형태가 SpinViewer 에서 사용가능한 형태입니다.

![image](https://user-images.githubusercontent.com/3255471/44186491-a86f6e80-a154-11e8-8d2d-8c2086f5fbb7.png)

## 2. 규칙

### 1. 자유로운 행 x 열 구성

  - 하나의 Sprite 이미지를 구성할 때 행(row)과 열(column)을 자유롭게 구성할 수 있습니다.

![https://www.chegg.com/homework-help/m-n-grid-graphs-m-n-grid-graph-represents-rectangular-street-chapter-6-problem-66e-solution-9780134468372-exc](https://user-images.githubusercontent.com/3255471/44186437-65ad9680-a154-11e8-89aa-1341d17ad510.png)

  - 다만 이 row, column 갯수를 잘 기억하여 SpinViewer 에 전달해주어야 합니다.
    - 이 row, col 갯수만 전달해주면 Viewer 에서는 알아서 재단해주기 때문에 전체 이미지 크기 혹은 개별 이미지 크기에 대한 고민은 하지 않아도 됩니다.

### 2. Sprite 를 구성하는 이미지의 크기는 동일

  - 하나의 Sprite Image 를 구성하기 위한 각 이미지는 모두 동일한 크기여야 합니다.

### 3. 각 구성 이미지에 대한 크기나 비율 제한 없음

  - 각 이미지 컷의 이미지의 너비, 높이에 대한 제약 사항은 없습니다.
  - 하나의 합쳐진 이미지의 크기는 각 기기와 브라우저 별 허용량에 따르며 SpinViewer 에서는 이에 대한 제한을 두지 않습니다.

### 4. Grid 형태에서는 빈 공간이 없어야 함

  - 아래와 같이 빈 공간이 생기면 안됩니다.

![image](https://user-images.githubusercontent.com/3255471/44186524-e53b6580-a154-11e8-813a-3beb7c23c09c.png)
