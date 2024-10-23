# Place this batch script into the root directory of your engine.
### Change `prerequisites` path at the very bottom to the relevant one for you.
### And change `ENGINE_NAME` on the 5th line to the one you need.
```bat
@echo off
set "variable=%~dp0"
set variable=%variable:~0,-1%

set "ENGINE_NAME={CustomNameHere}"

REM ================================================================================================================================================

echo Select an option:
echo 1. Register the Engine for Version Selector.
echo 2. Unregister the Engine for Version Selector.
echo 3. Install Prereqs of the Engine.
echo 0. Exit 
echo.

:reg_input
set /p "reg_input=Input: "
if "%reg_input%" == "0" (
    EXIT /B 0
) ELSE IF "%reg_input%" == "1" (
    call :Register
) ELSE IF "%reg_input%" == "2" (
    call :UnRegister
    pause
    EXIT /B 0
) ELSE IF "%reg_input%" == "3" (
    call :InstallPrereq
    pause
    EXIT /B 0
) ELSE (
    echo Invalid Input.
    goto :reg_input
)

REM ================================================================================================================================================

echo.
echo Would you like to install Prerequisites of the engine? [y/n]
set /p "Prereq_input=Input: "
if "%Prereq_input%" == "y" (
    call :InstallPrereq
)

REM ================================================================================================================================================

echo.
echo The Engine is Successfully Registered.
pause
EXIT /B 0


REM ================================================================================================================================================
REM ================================================================================================================================================
REM ================================================================================================================================================


:Register
    echo.
    echo Registering the Engine in the registry for Version Selector.
    echo Adding: %ENGINE_NAME%
    reg add "HKEY_CURRENT_USER\Software\Epic Games\Unreal Engine\Builds" /v %ENGINE_NAME% /d "%variable%" /f /t REG_SZ
EXIT /B 0


:UnRegister
    echo.
    echo Unregistering the Engine in the registry for Version Selector.
    reg delete "HKEY_CURRENT_USER\Software\Epic Games\Unreal Engine\Builds" /v %ENGINE_NAME% /f
EXIT /B 0


REM ================================================================================================================================================


:InstallPrereq
    echo.
    echo Installing prerequisites...
    start /wait .\Engine\Extras\Redist\en-us\UE4PrereqSetup_x64.exe
EXIT /B 0
```