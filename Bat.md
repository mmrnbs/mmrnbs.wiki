# 指定フォルダをバックアップ
バッチファイルは SJIS, CRLF で作成すること。
```
@echo off
setlocal enabledelayedexpansion

for /f "tokens=1-4 delims=/ " %%a in ('date /t') do (
    set YYYY=%%a
    set MM=%%b
    set DD=%%c
)
for /f "tokens=1-2 delims=: " %%a in ('time /t') do (
    set HH=%%a
    set MN=%%b
)
set SS=%time:~6,2%
set LOGFILE="C:\XXXX\%YYYY%%MM%%DD%_%HH%%MN%%SS%.log"

REM /s ... サブフォルダもコピー
REM /e ... 空フォルダもコピー
REM /MIR ... ミラーリング
REM /COPY:DAT 属性、タイムスタンプもコピー
robocopy <src> <dst> /s /e /MIR /COPY:DAT /LOG:%LOGFILE%
```