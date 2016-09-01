@echo.服務啟動......
@echo off
@sc create MyService binPath= "D:\ProjectFile\Personal\Practice\WanderServices\WanderServices.exe s" start= AUTO
@net start MyService
@echo off
@echo.啟動完畢
@pause


@echo.服務關閉
@echo off
@net stop MyService
@echo off
@echo.關閉結束
@pause


@echo.服務關閉
@echo off
@net stop MyService
@echo off
@echo.關閉結束
@echo.刪除服務
@echo off
@sc delete MyService
@echo off
@echo.刪除結束
@pause
