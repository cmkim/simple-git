# Git 살펴보기

<br>

## 로컬 저장소와 리모트 저장소
```mermaid
flowchart LR
  Local["내 컴퓨터<br/>(로컬 저장소)"]
  Remote["GitHub 서버<br/>(원격 저장소)"]

  Remote -- "git pull" --> Local
  Remote -- "git clone" --> Local
  Local -- "git push" --> Remote
```
### git clone : 최초 복사
GitHub 서버에서 내 컴퓨터로 git 저장소를 복사해 온다.

### git pull : 파일 다운로드
GitHub 서버의 변경 이력을 가져와 내 로컬 저장소에 반영한다.

### git push : 파일 업로드
내 작업물을 GitHub 서버에 업로드한다.

<br>

## 커밋 작성
```mermaid
flowchart LR
  WorkingDirectory["내 디렉토리<br/>(작업 디렉토리)"]
  StagingArea["준비 영역<br/>(스테이징 공간)"]
  LocalRepository[".git 디렉토리<br/>(로컬 저장소)"]

  WorkingDirectory -- "git add" --> StagingArea
  StagingArea -- "git commit" --> LocalRepository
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
0. 커밋 메시지를 포함하여 커밋 작성 : git commit
0. 내 작업물을 GitHub 서버에 업로드 : git push
