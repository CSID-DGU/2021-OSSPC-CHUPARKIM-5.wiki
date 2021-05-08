# **CHUPARKIM WIKI**

# **2021-OSSPC-CHUPARKIM-5**

### **TEAM5 CHUPARKIM**

[junghyun kim](https://github.com/Jay-the-notorious), [sangjune park](https://github.com/SJ-stk), [yejin chu](https://github.com/chuyeee)



Tetris Version up based on [PYTRIS](https://github.com/injekim/PYTRIS)

base source: [PYTRIS](https://github.com/injekim/PYTRIS)

## 협업 규칙

1. setup
    - 모든 자료는 Github을 통해 공유하도록 한다. 참고할 만한 자료는 구글 공유문서를 통해 업로드 날짜, 공유 목적을 포함한 짧은 메모와 함께 업로드한다. 구글 공유문서에 명시한 후 Github Reference Folder에 업로드 하도록 한다.
    - 개발환경

        ```markdown
        Ubuntu 16.04
        Python 3.8
        ```

2. github
    - commit message

        제목과 본문을 빈 행으로 구분

        제목을 50글자 내로 제한

        제목 첫글자는 대문자로 작성

        제목은 명령문을 사용하며 과거형을 사용하지 않는다

        본문의 각 행은 72글자 내로 제한

        어떻게 보다는 무엇과 왜를 설명한다

        Reference [https://blog.ull.im/engineering/2019/03/10/logs-on-git.html](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)

    - branch

        main

        배포 가능한 상태만을 관리한다.

        develop

        기능 개발을 위한 branch들을 병합하기 위해 사용한다.

        모든 기능이 추가되고 버그가 수정되어 배포가능한 안정적인 상태라면 develop branch를 main branch에 merge한다.

        feature

        새로운 기능 개발 및 버그 수정이 필요할 때마다 develop branch로부터 분기한다.

        개발이 완료되면 develop branch로 merge하여 팀원들과 공유한다.

        feature branch 이름은 [feature/기능요약] 형식을 사용한다.

    - code

        변수명, 함수명은 자유롭게 정한다. 하지만 새롭게 선언한 경우 반드시 주석처리를 통해 해당 변수나 함수의 목적을 밝히도록 한다.

    - issue

        버그 발생, 기능 추가 등 코드 수정시에 issue를 생성하여 의견을 주고받는다.

    - merge

        merge하기 위해서는 항상 pull request를 거친다.

        pull request가 있는 경우 해당 issue를 보고 반드시 피드백을 남긴다.

    - meeting

        회의는 매주 수요일과 일요일에 정기적으로 진행한다. 회의 시작 후 10분간은 현재 작업 상황에 대해 개략적으로 이야기하고 시작한다. 회의는 특별한 issue가 없어도 반드시 참석하는 것으로 하고, 회의 후에는 매번 스케줄을 re-mapping한다. 그리고 이를 반드시 구글 공유문서에 기록한다.

## 플로우차트 (대략적으로)
![flowchart1](https://user-images.githubusercontent.com/79244054/117539529-0c919980-b046-11eb-8502-15825a44456c.png)