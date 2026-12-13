# CytalixKernel

## Скачать Public Beta 2 (0.28)

**[Скачать ZIP для Windows и VirtualBox](https://github.com/olegtaran98-cell/CytalixKernel/releases/download/public-beta-2/CytalixKernel_Public_Beta_2.zip)** · [Страница релиза](https://github.com/olegtaran98-cell/CytalixKernel/releases/tag/public-beta-2)

CytalixKernel — экспериментальная 32-битная ОС для виртуальных машин x86 с BIOS. Вместо привычных папок она использует рабочие пространства: файл можно открыть по имени (`@name`) или идентификатору (`#ID`).

В Beta 2: английский интерфейс, рабочий стол до 1920×1080, файловый менеджер и лёгкий HTTPS-браузер Lumen. Браузер принимает HTML до 2 МиБ, но не выполняет JavaScript. Работа поиска Google не подтверждена.

### Запуск

Распакуйте ZIP и запустите `Start-Cytalix-VirtualBox.cmd`. Скрипт создаёт отдельную ВМ, не меняя старые ВМ и их диски. В папке `Raw/` есть два образа `.img`: загрузочный и пустой диск данных. Для запуска скриптом они не нужны. Не записывайте образы на физические диски.

В меню **Start** можно открыть **Files**, **Terminal** и **Lumen**. В терминале попробуйте `dir`.

### Выключение

В Cytalix выберите **Start → Shut down**. Можно также послать сигнал ACPI из VirtualBox, не выключая питание принудительно. Cytalix сохраняет завершённые изменения перед выключением. Если запись не удалась, сеанс остаётся открытым.

Загрузка, сохранение и реакция на ACPI проверены в QEMU. Нативный запуск в Windows/VirtualBox на тестовом стенде не подтверждён. Не храните в бете единственные копии данных.

### Предыдущая версия

[Public Beta 1](https://github.com/olegtaran98-cell/CytalixKernel/releases/tag/public-beta-1) оставлена в архиве релизов.
