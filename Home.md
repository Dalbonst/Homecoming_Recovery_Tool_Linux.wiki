Welcome to the Homecoming_Recovery_Tool_Linux wiki!
<h1><span>⚙️ Homecoming Recovery Tool</span></h1><p><strong><span>Restore the machine. Return to the world.</span></strong></p><p><span>An open-source Linux recovery utility for </span><strong><span>City of Heroes: Homecoming</span></strong><span>.</span></p><p><span>Homecoming Recovery Tool is designed to diagnose, repair, and restore broken game installations, launcher components, and common Wine-related issues on Linux.</span></p><blockquote><p><span>The machine may fail. The machine can be restored.</span></p></blockquote><div><hr></div><h3><span>Project status</span></h3><p><span>🚧 </span><strong><span>Under development</span></strong></p><p><span>The project is currently being developed and tested. Features and platform support may change.</span></p><h3><span>Supported environments</span></h3>
Environment | Status
-- | --
Arch Linux | Primary target
Arch-based distributions | Planned / testing
PortProton | Primary target
Wine | Planned / testing
Lutris | Planned
Bottles | Planned

<h2><span>🛡️ Safety first</span></h2><p><span>Recovery software should never make a bad situation worse.</span></p><p><span>The project follows these principles:</span></p><ul><li><p><span>No root privileges required by default.</span></p></li><li><p><span>No silent deletion of user files.</span></p></li><li><p><span>No unverified executable downloads.</span></p></li><li><p><span>No replacement of files before validation.</span></p></li><li><p><span>Backups before configuration changes.</span></p></li><li><p><span>Explicit confirmation before potentially destructive operations.</span></p></li><li><p><span>Official Homecoming sources wherever possible.</span></p></li></ul><h2><span>🧪 Development</span></h2><p><span>Contributions, bug reports, and testing feedback are welcome.</span></p><p><span>See </span><a href="CONTRIBUTING.md"><span>CONTRIBUTING.md</span></a><span> for development guidelines.</span></p><h2><span>📜 Disclaimer</span></h2><p><span>Homecoming Recovery Tool is an independent community project.</span></p><p><span>It is not affiliated with, endorsed by, or officially supported by the City of Heroes: Homecoming team.</span></p><p><span>All game trademarks and related rights belong to their respective owners.</span></p><h2><span>📄 License</span></h2><p><span>MIT License. See </span><a href="LICENSE"><span>LICENSE</span></a><span>.</span></p><div><hr></div><p><strong><span>Restore the machine. Return to the world.</span></strong></p># ⚙️ Homecoming Recovery Tool

**Restore the machine. Return to the world.**

An open-source Linux recovery utility for **City of Heroes: Homecoming**.

Homecoming Recovery Tool is designed to diagnose, repair, and restore broken game installations, launcher components, and common Wine-related issues on Linux.

> The machine may fail. The machine can be restored.

---

### Project status

🚧 **Under development**

The project is currently being developed and tested. Features and platform support may change.

### Supported environments

| Environment | Status |
|---|---|
| Arch Linux | Primary target |
| Arch-based distributions | Planned / testing |
| PortProton | Primary target |
| Wine | Planned / testing |
| Lutris | Planned |
| Bottles | Planned |

---

## ⚔️ Features

The project aims to provide:

- **Installation Detection** — automatically locate Homecoming installations and Wine prefixes.
- **Launcher Recovery** — detect and restore damaged launcher components.
- **Game Data Verification** — verify installed files using official manifests and checksums.
- **Game Data Recovery** — download missing or corrupted files.
- **Wine Diagnostics** — identify common Wine and compatibility issues.
- **PortProton Support** — diagnose launch environments and graphical session problems.
- **Backup & Restore** — preserve configuration before applying repairs.
- **Integrity Verification** — validate the installation after recovery.

Only implemented and tested features will be marked as supported.

## 🛠️ Installation

### Requirements

- Linux
- Python 3
- Git
- A working internet connection for online recovery

Additional dependencies will be documented as they become necessary.

### Clone the repository

```bash
git clone https://github.com/USERNAME/homecoming-recovery-tool.git
cd homecoming-recovery-tool
```

### Run

```bash
python3 hc-recovery.py
```

> Installation and recovery instructions will be updated as the project matures.

## 🔧 Recovery modes

The planned command interface:

| Command | Description |
|---|---|
| `scan` | Detect Homecoming installations |
| `audit` | Inspect installation health |
| `repair-launcher` | Repair launcher components |
| `repair-game` | Restore missing or corrupted game files |
| `verify` | Verify installation integrity |
| `full-repair` | Run the complete recovery procedure |
| `backup` | Create a backup |

## 🛡️ Safety first

Recovery software should never make a bad situation worse.

The project follows these principles:

- No root privileges required by default.
- No silent deletion of user files.
- No unverified executable downloads.
- No replacement of files before validation.
- Backups before configuration changes.
- Explicit confirmation before potentially destructive operations.
- Official Homecoming sources wherever possible.

## 🧪 Development

Contributions, bug reports, and testing feedback are welcome.

See [[CONTRIBUTING.md](https://github.com/Dalbonst/Homecoming_Recovery_Tool_Linux/wiki/CONTRIBUTING.md)](CONTRIBUTING.md) for development guidelines.

## 📜 Disclaimer

Homecoming Recovery Tool is an independent community project.

It is not affiliated with, endorsed by, or officially supported by the City of Heroes: Homecoming team.

All game trademarks and related rights belong to their respective owners.

## 📄 License

MIT License. See [[LICENSE](https://github.com/Dalbonst/Homecoming_Recovery_Tool_Linux/wiki/LICENSE)](LICENSE).

---

**Restore the machine. Return to the world.**

# ⚙️ Homecoming Recovery Tool

**Восстанови машину. Вернись в мир.**

Открытая утилита для диагностики, восстановления и проверки City of Heroes: Homecoming на Linux.

Homecoming Recovery Tool предназначен для восстановления повреждённых установок игры, компонентов лаунчера и устранения распространённых проблем совместимости Wine.

> Машина может выйти из строя. Машину можно восстановить.

---

### Статус проекта

🚧 **В разработке**

Проект находится на стадии разработки и тестирования. Возможности и поддерживаемые платформы могут меняться.

### Поддерживаемые среды

| Среда | Статус |
|---|---|
| Arch Linux | Основная платформа |
| Производные Arch Linux | Планируется / тестируется |
| PortProton | Основная цель |
| Wine | Планируется / тестируется |
| Lutris | Планируется |
| Bottles | Планируется |

---

## ⚔️ Возможности

Проект нацелен на реализацию следующих функций:

- **Поиск установки** — автоматическое обнаружение Homecoming и Wine-префиксов.
- **Восстановление лаунчера** — поиск и восстановление повреждённых компонентов.
- **Проверка игровых данных** — проверка файлов по официальным манифестам и контрольным суммам.
- **Восстановление игровых данных** — загрузка отсутствующих или повреждённых файлов.
- **Диагностика Wine** — поиск распространённых проблем совместимости.
- **Поддержка PortProton** — проверка окружения запуска и проблем графической сессии.
- **Резервное копирование** — сохранение конфигураций перед исправлениями.
- **Проверка целостности** — контроль состояния установки после восстановления.

В документации будут отмечаться только реально реализованные и протестированные возможности.

## 🛠️ Установка

### Требования

- Linux
- Python 3
- Git
- Подключение к интернету для онлайн-восстановления

Дополнительные зависимости будут указаны по мере развития проекта.

### Клонирование репозитория

```bash
git clone https://github.com/USERNAME/homecoming-recovery-tool.git
cd homecoming-recovery-tool
```

### Запуск

```bash
python3 hc-recovery.py
```

## 🔧 Режимы восстановления

Планируемый интерфейс команд:

| Команда | Назначение |
|---|---|
| `scan` | Поиск установки Homecoming |
| `audit` | Проверка состояния установки |
| `repair-launcher` | Восстановление компонентов лаунчера |
| `repair-game` | Восстановление игровых файлов |
| `verify` | Проверка целостности |
| `full-repair` | Полное восстановление |
| `backup` | Создание резервной копии |

## 🛡️ Безопасность

Инструмент восстановления не должен усугублять существующие проблемы.

Основные принципы:

- По умолчанию не требует root-привилегий.
- Не удаляет пользовательские файлы без согласия.
- Не загружает непроверенные исполняемые файлы.
- Не заменяет файлы до проверки.
- Создаёт резервные копии перед изменением конфигураций.
- Запрашивает подтверждение перед потенциально опасными операциями.
- По возможности использует официальные источники Homecoming.

## 🧪 Разработка

Мы приветствуем предложения, сообщения об ошибках и помощь в тестировании.

См. [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 Отказ от ответственности

Homecoming Recovery Tool — независимый проект сообщества.

Он не связан с командой City of Heroes: Homecoming, не одобрен ею и не является официальным инструментом поддержки игры.

Все права на игровые товарные знаки принадлежат их соответствующим владельцам.

## 📄 Лицензия

MIT License. Подробности — в файле [LICENSE](LICENSE).

---

**Восстанови машину. Вернись в мир.**