# CytalixKernel

## Скачать Public Beta 1

**[Скачать ZIP для Windows и VirtualBox](https://github.com/olegtaran98-cell/CytalixKernel/releases/download/public-beta-1/CytalixKernel_Public_Beta_1.zip)** · [Страница релиза и список изменений](https://github.com/olegtaran98-cell/CytalixKernel/releases/tag/public-beta-1)

**Public Beta 1** — экспериментальная 32-битная ОС для виртуальных машин x86 с BIOS. Вместо привычных папок она использует рабочие пространства: файл можно открыть по имени (`@name`) или по идентификатору (`#ID`).

## Запуск

Распакуйте ZIP и запустите `Start-Cytalix-VirtualBox.cmd`. Скрипт создаёт отдельную виртуальную машину, не меняя старые ВМ и их диски. Для первого знакомства: `dir` в терминале или `F2` для рабочего стола.

## Выключение

В VirtualBox выберите **Machine → ACPI Shutdown** или **Send the shutdown signal** при закрытии окна. Cytalix сохраняет завершённые изменения и выключает гостя. Если запись не удалась, сеанс остаётся открытым.

Реакция на сигнал хоста проверена в QEMU; запуск в VirtualBox пока не проверен. Не храните в бете единственные копии данных.
