# 💡 Submodule 사용법

- submodule 적용

```bash
git submodule add {서브모듈 레포지토리 URL}
```

- submodule 위치 변경

```bash
git mv old/path/to/module new/path/to/module
```

# 👩🏻‍👧🏻‍👦🏻 팀원 프로젝트 Submodule 적용

> 메인 프로젝트를 clone 하기 전이라면 [1번](#1-메인-프로젝트-clone-시-submodule-프로젝트까지-한-번에-적용) 항목 수행

> 메인 프로젝트를 이미 clone 했다면 [2번](#2-submodule-초기화) 항목 수행

## 1. 메인 프로젝트 clone 시 submodule 프로젝트까지 한 번에 적용

```bash
git clone --recurse-submodules {메인 프로젝트 URL}
```

## 2. submodule 초기화

> 아래 명령어들은 최초 1회 수행

- submodule 초기화

```bash
git submodule init
```

- 메인 레포지토리가 기억하는 submodule의 특정 커밋 시점으로 업데이트

```bash
git submodule update
```

# ✨ Submodule 프로젝트의 새로운 커밋 가져오기

- 로컬 서브모듈과 원격 서브모듈이 다를 경우 업데이트 후 머지

```bash
git submodule update --remote --merge
```

# 📢 PR 병합 후 원격 저장소의 최신 내역을 로컬 저장소로 병합할 때

### 1. 원격 저장소의 최신 내역을 로컬 저장소의 main 브랜치로 끌어오기

```bash
git pull origin main
```

### 2. 저장소가 기억하는(참조하는) submodule의 커밋 시점으로 업데이트

```bash
git submodule update --rebase
```

- `git submoddule update` : 저장소에서 참조하고 있는 submodule의 커밋 히스토리를 .gitmodules 파일에 지정된 커밋으로 업데이트


- `rebase` : 병합 시 변경 내역 위에 로컬 커밋을 다시 적용 (로컬 커밋을 일시적으로 제거 후 새로운 변경 사항 적용한 뒤에 다시 로컬 커밋을 새로운 변경 사항 위에 적용) (선형 커밋 기록 생성)

## ⚠️ 주의사항

- submodule 프로젝트의 변경 사항은 메인 프로젝트보다 먼저 `push` & `pull` 해야 한다.

# Ref

- [참고 블로그](https://tecoble.techcourse.co.kr/post/2021-07-31-git-submodule/)