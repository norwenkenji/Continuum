# 2026-12-18 - Перевод проекта на .NET 8

## Задача

В учебной аудитории стоит Visual Studio 2022, которая не поддерживает нацеливание на .NET 10: при открытии проекта выходила ошибка «текущая Visual Studio не поддерживает нацеливание .NET 10.0, выберите .NET 9.0 или более раннюю версию или используйте Visual Studio версии 17.16 или выше». Нужно перевести всё решение на .NET 8, чтобы проект открывался и собирался в шарге.

## Что сделано

- Три проекта: `Continuum.Core` - `net8.0`, `Continuum.App` - `net8.0-windows`, `Continuum.Tests` - `net8.0-windows`.
- Пакеты: `Microsoft.EntityFrameworkCore.Sqlite` и `Microsoft.EntityFrameworkCore.Design` 8.0.34, `Microsoft.Data.Sqlite` 8.0.34, `Microsoft.Extensions.DependencyInjection` и `Microsoft.Extensions.Logging.Debug` 8.0.1; тестовые: `Microsoft.NET.Test.Sdk` 17.12.1 (совместим со старым VS 2022), `xunit` 2.9.3, `xunit.runner.visualstudio` 2.8.2 (вместо 4.0.0).
- Миграция `20261115123052_InitialCreate` оставлена с тем же идентификатором: существующие базы не перемигрируются заново. В Designer и снимке модели `ProductVersion` обновлена с 10.0.14 на 8.0.34.
- Исправлено предупреждение CS1998 в `SessionSupervisorTests` (async-метод без await - заменён на `Task.CompletedTask`); на нём сборка SDK 8 давала 1 предупреждение.
- Документация: в `readme.md`, `docs/ТЗ.md`, `docs/ТЗ.docx` и `docs/ПЗ.docx` упоминания .NET 10 / net10.0 / EF Core 10 заменены на .NET 8 / net8.0 / EF Core 8.

## Проверка

- `dotnet build Continuum.sln` - 0 ошибок, 0 предупреждений под SDK 8.0.428 (проверялось с временным `global.json`, затем убран) и под SDK 10.0.403 (он также целится в net8.0).
- `dotnet test` - 331/331 зелёные на `net8.0` под обоими SDK.
- Демо-режим на чистом профиле: `Continuum.exe --demo` - окно открывается, демо-база создаётся (миграция EF Core 8), 45 событий, снапшот, самовыход.
- Публикация self-contained (`-r win-x64 --self-contained true`) - 265 файлов, демо-цикл в опубликованной версии работает.

## Замечания

- `global.json` в репозиторий не добавлялся: проект собирается любым установленным SDK 8+ и открывается в VS 2022 с .NET 8 SDK.
- Временный `global.json` создавался только для проверки сборки именно SDK 8.0.428, затем удалён.
