
* jar 파일 조회

```bat
@echo off
setlocal

REM 프로젝트 루트와 libs 디렉토리 설정
set PROJECT_ROOT=D:\dev\workspace\batchLogAnalyze
set LIBS_DIR=%PROJECT_ROOT%\libs

REM Gradle 캐시 경로
set GRADLE_CACHE=%USERPROFILE%\.gradle\caches\modules-2\files-2.1

echo Checking required JARs in Gradle cache...

REM Spring Boot & Spring Web (2.3.12.RELEASE)
if exist "%GRADLE_CACHE%\org.springframework.boot\spring-boot\2.3.12.RELEASE" (
    echo Found spring-boot-2.3.12.RELEASE
) else (
    echo Missing spring-boot-2.3.12.RELEASE
)

if exist "%GRADLE_CACHE%\org.springframework.boot\spring-boot-starter\2.3.12.RELEASE" (
    echo Found spring-boot-starter-2.3.12.RELEASE
) else (
    echo Missing spring-boot-starter-2.3.12.RELEASE
)

if exist "%GRADLE_CACHE%\org.springframework.boot\spring-boot-starter-web\2.3.12.RELEASE" (
    echo Found spring-boot-starter-web-2.3.12.RELEASE
) else (
    echo Missing spring-boot-starter-web-2.3.12.RELEASE
)

REM Spring Core / Web (5.2.22.RELEASE)
if exist "%GRADLE_CACHE%\org.springframework\spring-core\5.2.22.RELEASE" (
    echo Found spring-core-5.2.22.RELEASE
) else (
    echo Missing spring-core-5.2.22.RELEASE
)

if exist "%GRADLE_CACHE%\org.springframework\spring-web\5.2.22.RELEASE" (
    echo Found spring-web-5.2.22.RELEASE
) else (
    echo Missing spring-web-5.2.22.RELEASE
)

REM Spring Boot Starter Test (2.3.12.RELEASE)
if exist "%GRADLE_CACHE%\org.springframework.boot\spring-boot-starter-test\2.3.12.RELEASE" (
    echo Found spring-boot-starter-test-2.3.12.RELEASE
) else (
    echo Missing spring-boot-starter-test-2.3.12.RELEASE
)

REM JUnit 5 Jupiter (5.7.2)
if exist "%GRADLE_CACHE%\org.junit.jupiter\junit-jupiter\5.7.2" (
    echo Found junit-jupiter-5.7.2
) else (
    echo Missing junit-jupiter-5.7.2
)

REM JUnit Platform (1.7.2)
if exist "%GRADLE_CACHE%\org.junit.platform\junit-platform-commons\1.7.2" (
    echo Found junit-platform-commons-1.7.2
) else (
    echo Missing junit-platform-commons-1.7.2
)

if exist "%GRADLE_CACHE%\org.junit.platform\junit-platform-launcher\1.7.2" (
    echo Found junit-platform-launcher-1.7.2
) else (
    echo Missing junit-platform-launcher-1.7.2
)

echo Check complete.
endlocal

```

* gradle cache jar 파일 복사

```bat
@echo off
setlocal

REM 프로젝트 루트와 libs 디렉토리 설정
set PROJECT_ROOT=D:\dev\workspace\batchLogAnalyze
set LIBS_DIR=%PROJECT_ROOT%\libs

if not exist "%LIBS_DIR%" mkdir "%LIBS_DIR%"

REM Gradle 캐시 경로
set GRADLE_CACHE=%USERPROFILE%\.gradle\caches\modules-2\files-2.1

echo Copying required JARs to %LIBS_DIR% ...

REM Spring Boot & Spring Web (2.3.12.RELEASE)
for /r "%GRADLE_CACHE%\org.springframework.boot\spring-boot\2.3.12.RELEASE" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y
for /r "%GRADLE_CACHE%\org.springframework.boot\spring-boot-starter\2.3.12.RELEASE" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y
for /r "%GRADLE_CACHE%\org.springframework.boot\spring-boot-starter-web\2.3.12.RELEASE" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y

REM Spring Core / Web (5.2.22.RELEASE)
for /r "%GRADLE_CACHE%\org.springframework\spring-core\5.2.22.RELEASE" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y
for /r "%GRADLE_CACHE%\org.springframework\spring-web\5.2.22.RELEASE" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y

REM Spring Boot Starter Test (2.3.12.RELEASE)
for /r "%GRADLE_CACHE%\org.springframework.boot\spring-boot-starter-test\2.3.12.RELEASE" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y

REM JUnit 5 Jupiter (5.7.2)
for /r "%GRADLE_CACHE%\org.junit.jupiter\junit-jupiter\5.7.2" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y

REM JUnit Platform (1.7.2)
for /r "%GRADLE_CACHE%\org.junit.platform\junit-platform-commons\1.7.2" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y
for /r "%GRADLE_CACHE%\org.junit.platform\junit-platform-launcher\1.7.2" %%f in (*.jar) do copy "%%f" "%LIBS_DIR%" /Y

echo Done.
endlocal

```
