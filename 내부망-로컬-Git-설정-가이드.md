알겠습니다 jk님 🙌 오늘 대화에서 정리한 **내부망 로컬 Git 설정 가이드**를 GitHub Wiki에 올릴 수 있는 **Markdown 문서** 형태로 정리해드릴게요.  

---

# 내부망 로컬 Git 설정 가이드

망분리 환경에서 원격 레포지토리 없이 로컬 Git만 사용하는 경우의 설정 및 작업 절차를 정리합니다.  

---

## 📌 초기화 및 기본 설정

### **저장소 초기화**
```bash
git init
```
- 현재 디렉토리를 Git 저장소로 초기화  
- `.git` 폴더 생성 → 버전 관리 시작  

---

### **파일 추가**
```bash
git add .
```
- 모든 변경 파일을 Staging Area에 올림  
- 커밋 준비 상태로 전환  

---

### **첫 커밋 생성**
```bash
git commit -m "Initial commit for batchLogAnalyze project"
```
- Staging Area의 파일을 저장소에 기록  
- 커밋 메시지로 변경 내역 설명  

---

### **브랜치 이름 변경**
```bash
git branch -M main
```
- 기본 브랜치를 `main`으로 변경  
- 필요 시 `master` 유지 가능  

---

### **원격 레포 제거**
```bash
git remote remove origin
```
- 원격 레포지토리 연결 해제  
- 내부망에서 로컬 Git만 사용할 경우 필요  

---

## 📌 상태 확인 및 관리

### **상태 확인**
```bash
git status
```
- 현재 작업 디렉토리와 Staging Area 상태 확인  
- 커밋 준비 여부, 무시된 파일 확인 가능  

---

### **무시 규칙 확인**
```bash
git status --ignored
```
- `.gitignore`에 의해 무시되는 파일 목록 확인  
- Eclipse 메타파일(`.project`, `.classpath`, `.settings/`) 등이 정상적으로 제외되는지 검증  

---

### **추적 해제**
```bash
git rm --cached .project
```
- 이미 Git에 올라간 `.project` 파일을 추적 대상에서 제거  
- 이후 `.gitignore` 규칙에 따라 무시됨  
- 단, Git에 추가된 적이 없으면 “pathspec did not match” 오류 발생  

---

## 📌 .gitignore 관리

### 예시 규칙
```gitignore
# IDE
.classpath
.project
.settings/
.idea/
.vscode/

# Build
build/
target/

# Logs
*.log

# Runtime
/bin/
/out/
/dist/
```

- Eclipse 메타파일 및 빌드 산출물 제외  
- 필요 시 강제로 추가: `git add -f filename`  

---

## 📌 CRLF/LF 경고 처리

### **경고 메시지**
```
warning: LF will be replaced by CRLF
```
- 단순 경고, Git이 OS에 맞게 줄바꿈 변환하는 과정  
- 특별한 조치 필요 없음  

### **자동 변환 설정**
```bash
git config --global core.autocrlf true
```
- 윈도우 환경에서 LF ↔ CRLF 변환을 자동 관리  

---

## 🚀 최종 요약
1. `git init` → 저장소 초기화  
2. `git add .` → 파일 추가  
3. `git commit -m "..."` → 첫 커밋 생성  
4. `git branch -M main` → 브랜치 이름 변경  
5. `git remote remove origin` → 원격 제거 (로컬만 사용 시)  
6. `git status` / `git status --ignored` → 상태 및 무시 규칙 확인  
7. `.gitignore` 관리 → Eclipse 메타파일 및 빌드 산출물 제외  
8. CRLF 경고는 무시 가능, 필요 시 `core.autocrlf` 설정  

---

👉 이 문서를 GitHub Wiki에 올려두면 jk님이 다음에 같은 작업을 진행할 때 **체크리스트처럼 순서대로 따라가기만 하면 로컬 Git 환경을 안정적으로 세팅**할 수 있습니다.