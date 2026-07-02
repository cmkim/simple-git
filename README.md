# Git 살펴보기

<br>

## 로컬 저장소와 리모트 저장소
로컬 저장소는 내 컴퓨터의 작업 공간이고, 원격 저장소는 팀원과 변경 이력을 공유하는 서버 저장소이다.
```mermaid
flowchart LR
  Local["내 컴퓨터<br/>(로컬 저장소)"]
  Remote["GitHub 서버<br/>(원격 저장소)"]

  Remote -- "git pull" --> Local
  Remote -- "git clone" --> Local
  Local -- "git push" --> Remote
```
### git clone : 저장소 최초 복사
GitHub 서버에서 내 컴퓨터로 git 저장소를 복사해 온다.

### git pull : 변경 내용 다운로드
GitHub 서버의 변경 이력을 가져와 내 로컬 저장소에 반영한다.

### git push : 작업물 업로드
내 작업물(커밋)을 GitHub 서버에 업로드한다.

<br>

## 커밋 작성
로컬에서 수정한 내용은 커밋으로 묶어서 관리한다.   
git은 수정한 파일 전체를 바로 커밋하지 않고, 먼저 준비 영역에 올린 변경 내용만 커밋으로 기록한다.
```mermaid
flowchart LR
  subgraph MyComputer["내 컴퓨터"]
    direction LR

    WorkingDirectory["내 디렉토리<br/>(작업 디렉토리)"]
    StagingArea["준비 영역<br/>(스테이징 공간)"]
    LocalRepository[".git 디렉토리<br/>(로컬 저장소)"]

    WorkingDirectory -- "git add" --> StagingArea
    StagingArea -- "git commit" --> LocalRepository
  end
```
### git add : 파일 선별
커밋에 포함할 변경 내용을 준비 영역에 올린다.

### git commit : 커밋 생성
준비 영역의 변경 내용을 커밋으로 만든다.

<br>

## 일상적인 작업 흐름
1. 팀원의 최신 작업물을 다운로드 : git pull
0. 내 작업 디렉토리의 파일을 수정
0. 커밋에 포함할 변경 내용을 선별 : git add
0. 커밋에 포함될 내용 확인 : git status
0. 커밋 메시지를 포함하여 커밋 작성 : git commit
0. 내 작업물을 GitHub 서버에 업로드 : git push

<br>

## 앞으로 살펴보면 좋은 내용들
- git branch 개념
- 브랜치 merge 사용 방법
- 브랜치 병합 시 충돌 처리 방법
