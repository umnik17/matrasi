# Настройка Git для Windows (Claude Code)

Если вы видите ошибку:

> Загрузите Git для Windows или установите переменную среды CLAUDE_CODE_GIT_BASH_PATH на исполняемый файл Git, а затем перезапустите приложение.

Выполните один из двух вариантов:

---

## Вариант 1: Установить Git для Windows

1. Скачайте установщик с официального сайта: https://git-scm.com/download/win
2. Запустите установщик и следуйте инструкциям (настройки по умолчанию подходят)
3. Убедитесь, что Git добавлен в PATH (это опция в установщике, включена по умолчанию)
4. Перезапустите терминал / приложение Claude Code

Проверка установки:

```cmd
git --version
```

---

## Вариант 2: Указать путь через переменную среды

Если Git уже установлен, но приложение его не находит, укажите путь вручную.

### Найти путь к git.exe

Стандартные расположения:

- `C:\Program Files\Git\bin\git.exe`
- `C:\Program Files (x86)\Git\bin\git.exe`
- `C:\Users\<имя_пользователя>\AppData\Local\Programs\Git\bin\git.exe`

Или выполните в CMD:

```cmd
where git
```

### Установить переменную среды

**Через CMD (временно, для текущей сессии):**

```cmd
set CLAUDE_CODE_GIT_BASH_PATH=C:\Program Files\Git\bin\git.exe
```

**Через PowerShell (временно, для текущей сессии):**

```powershell
$env:CLAUDE_CODE_GIT_BASH_PATH = "C:\Program Files\Git\bin\git.exe"
```

**Постоянно (через системные переменные):**

1. Нажмите `Win + R`, введите `sysdm.cpl`, нажмите Enter
2. Перейдите на вкладку **Дополнительно** → **Переменные среды**
3. В разделе **Переменные среды пользователя** нажмите **Создать**
4. Имя переменной: `CLAUDE_CODE_GIT_BASH_PATH`
5. Значение переменной: полный путь к `git.exe` (например, `C:\Program Files\Git\bin\git.exe`)
6. Нажмите **ОК** и перезапустите приложение

**Постоянно через PowerShell:**

```powershell
[Environment]::SetEnvironmentVariable("CLAUDE_CODE_GIT_BASH_PATH", "C:\Program Files\Git\bin\git.exe", "User")
```

---

## После настройки

Перезапустите Claude Code. Ошибка должна исчезнуть.
