code 


@echo off
setlocal
if "%~2"=="" (echo Usage: %~nx0 encode^|decode Folder & exit /b 1)

set "MODE=%~1"
set "FOLDER=%~2"
if "%FOLDER:~-1%"=="\" set "FOLDER=%FOLDER:~0,-1%"

set "SEVENZ=7z.exe"
if exist "%ProgramFiles%\7-Zip\7z.exe" set "SEVENZ=%ProgramFiles%\7-Zip\7z.exe"
if exist "%ProgramFiles(x86)%\7-Zip\7z.exe" set "SEVENZ=%ProgramFiles(x86)%\7-Zip\7z.exe"

if /i "%MODE%"=="encode" goto :encode
if /i "%MODE%"=="decode" goto :decode
exit /b 1

:encode
if exist "%FOLDER%.zip*" del /q "%FOLDER%.zip*"
"%SEVENZ%" a -tzip -v1m "%FOLDER%.zip" "%FOLDER%" >nul
if errorlevel 1 (echo 7-Zip failed & exit /b 1)
for %%F in ("%FOLDER%.zip.*") do certutil -encode "%%F" "%%F.txt" >nul
echo Done. TXT files are next to %FOLDER%.zip.001 etc.
exit /b 0

:decode
for %%F in ("%FOLDER%\*.txt") do certutil -decode "%%F" "%%~dpnF" >nul 2>&1
for %%F in ("%FOLDER%\*.zip.001") do "%SEVENZ%" x "%%F" -o"%FOLDER%" -y >nul
echo Done. Original folder restored inside %FOLDER%.
exit /b 0






script.bat encode "C:\Data\MyFolder"

This creates:

text
MyFolder.zip.001.txt
MyFolder.zip.002.txt
...


script.bat decode "C:\Received"
The script decodes every .txt back to its .zip.001 / .zip.002 volume, then 7‑Zip extracts the original MyFolder inside C:\Received.

.\python.exe get-pip.py --no-index --find-links=C:\path\to\pip_offline


cd C:\portable_python
.\Scripts\pip.exe install --no-index --find-links=C:\impacket_offline impacket
