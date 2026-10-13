Welcome to the WSL wiki!
Команды

Как обновить WSL до актуального состояния

Откройте PowerShell или Терминал Windows от имени администратора.
Выполните команду обновления: powershell
wsl --update
Используйте код с осторожностью.
Чтобы проверить текущую версию и статус WSL, воспользуйтесь: powershell
wsl --status
wsl --version
Используйте код с осторожностью.
Как установить конкретный дистрибутив Linux (например, Ubuntu или Debian)

[1](https://learn.microsoft.com/en-us/windows/wsl/compare-versions) . Посмотреть список доступных дистрибутивов в режиме онлайн: powershell
wsl --list --online
Используйте код с осторожностью.
[2](https://learn.microsoft.com/ru-ru/windows/wsl/install) . Установите нужный дистрибутив (например, Ubuntu): powershell
wsl --install -d Ubuntu
Используйте код с осторожностью.
[3](https://learn.microsoft.com/ru-ru/windows/wsl/basic-commands) . Переключите уже установленный дистрибутив на WSL 2 (если требуется): powershell
wsl --set-version <Название_дистрибутива> 2
Используйте код с осторожностью.
Если вы хотите установить конкретную версию (например, Ubuntu 22.04 или 24.04), напишите, какой именно дистрибутив вам нужен — я подскажу ту команду.