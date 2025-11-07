@echo off
cls
echo hello
echo 

timeout /t 2 >nul

:loop
start cmd /c "echo YOU ARE IN IDIOT & pause"
goto loop
