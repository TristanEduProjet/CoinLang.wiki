# AppVeyor

La configuration est au maximum du côté de la plateforme pour ne pas avoir à modifier le dépôt si une modification est nécessaire.

## YAML
`appveyor.yml`
```yaml
version: 1.0.{build}-{branch}

pull_requests:
  do_not_increment_build_number: true

init:
- cmd: title=testt && tasklist /v /fo csv | findstr /i "testt"

environment:
  GnuWin32: C:\GnuWin32
  APPVEYOR_RDP_PASSWORD:
    secure: DZJaNc0LDPnhHVJnTGROHA==
  FOR_PARAM: '%%a'
  FOR_PCR: '%%'
  matrix:
  - MinGW: C:\MinGW
    MSYS: C:\MinGW\msys\1.0
  - MinGW: C:\mingw-w64\i686-5.3.0-posix-dwarf-rt_v4-rev0\mingw32
    MSYS: C:\msys64
  - MinGW: C:\mingw-w64\i686-6.3.0-posix-dwarf-rt_v5-rev1\mingw32
    MSYS: C:\msys64
  - MinGW: C:\mingw-w64\x86_64-6.3.0-posix-seh-rt_v5-rev1\mingw64
    MSYS: C:\msys64

install:
- cmd: >-
    set PATH=%MSYS%;%MSYS%\bin;%MSYS%\usr\bin;%PATH%
    if not exist %GnuWin32% mkdir %GnuWin32%
    wget -nc --no-check-certificate -P %GnuWin32% "http://downloads.sourceforge.net/gnuwin32/bison-2.4.1-bin.zip"
    wget -nc --no-check-certificate -P %GnuWin32% "http://downloads.sourceforge.net/gnuwin32/bison-2.4.1-dep.zip"
    wget -nc --no-check-certificate -P %GnuWin32% "http://downloads.sourceforge.net/gnuwin32/flex-2.5.4a-1-bin.zip"
    7z x %GnuWin32%\*.zip -aos -y -o%GnuWin32%
    set PATH=%MinGW%;%MinGW%\bin;%GnuWin32%;%GnuWin32%\bin;%PATH%
    git --version
    gcc --version
    mingw32-make --version
    flex --version
    bison --version

cache: C:\GnuWin32

build_script:
- cmd: mingw32-make

test_script:
- cmd: >-
    echo setlocal enabledelayedexpansion > test.cmd
    echo if exist files_tests.txt ( >> test.cmd
    echo   for /f "tokens=*" %FOR_PCR%%FOR_PARAM% in ('type files_tests.txt') do ( >> test.cmd
    echo     set line=%FOR_PCR%%FOR_PARAM% >> test.cmd
    echo     echo === !line! === >> test.cmd
    echo     minicoin -f !line! >> test.cmd
    echo     if !errorlevel! neq 0 ( >> test.cmd
    echo         echo Failed with error #%FOR_PCR%errorlevel%FOR_PCR%. >> test.cmd
    echo         @rem exit /b !errorlevel! >> test.cmd
    echo         goto :EOF >> test.cmd
    echo     ) >> test.cmd
    echo     echo. >> test.cmd
    echo   ) >> test.cmd
    echo ) else ( >> test.cmd
    echo     echo "No tests found" >> test.cmd
    echo ) >> test.cmd
    test.cmd

notifications:
- provider: GitHubPullRequest
  on_build_success: true
  on_build_failure: true
  on_build_status_changed: true
```
