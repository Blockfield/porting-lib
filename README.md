# Porting Lib — зеркало артефактов

Mirror of the [Porting Lib](https://github.com/Fabricators-of-Create/Porting-Lib) modules used by the Blockfield builds. The source project is maintained by Fabricators of Create.

Unmodified JARs live in Releases; no mod binaries are committed. This mirror does not relicense upstream.

## Описание релиза

Файл `release-notes/<тег>.md` хранится в этом репозитории. Его содержимое используется
как тело GitHub Release и как вложение `release-notes.md`.
[Формат и подготовка](https://github.com/Blockfield/blockfield-client/blob/main/docs/RELEASE-NOTES.md)
описаны в клиентском репозитории; используйте его `scripts/release-notes-tool.py`
из проверенного клона для команд `skeleton` и `check` с параметрами
`--repository Blockfield/porting-lib`, `--version <тег>` и `--kind resource`.
Укажите `backfilled: false`, а в `previous_version` — последнюю опубликованную
версию этой линии.

Публикуйте новый артефакт с контрольными суммами и описанием; старые релизы
не перезаписывайте. После выпуска обновите соответствующие пины сборки.

## Патч loot

`porting_lib_loot` собирается скриптом `scripts/patch.py` (`just build`):
вход -- опубликованный релиз этого же репозитория (неизменённый апстрим,
проверяется по SHA512 из `SHA256SUMS`), выход -- `files/mods/*-bf1.jar`, где
пустой реестр `porting_lib:global_loot_modifier_serializers` отвязан от
корневой карты (иначе ванила пишет ERROR на старте). Игровой контент не
меняется -- сборка сверяет все записи с входом. `BUILD-SHA256SUMS` описывает
каноническую локальную сборку.

Вход скачивается через GitHub API (зеркало приватное): нужен `GITHUB_TOKEN`
(в CI есть всегда, локально -- `export GITHUB_TOKEN=$(gh auth token)`).
Уже лежащий `files/mods/<upstream>.jar` используется без сети.

## Loot module provenance and license

The [`import-2.53.0` release](https://github.com/Blockfield/porting-lib/releases/tag/import-2.53.0) mirrors the unmodified `porting_lib_loot-3.1.0-beta.90+1.21.1.jar`. Its SHA-512 matches the [upstream Maven artifact](https://mvn.devos.one/snapshots/io/github/fabricators_of_create/Porting-Lib/loot/3.1.0-beta.90%2B1.21.1/loot-3.1.0-beta.90%2B1.21.1.jar) published by [Fabricators of Create snapshot build 90](https://github.com/Fabricators-of-Create/Porting-Lib/actions/runs/32096515969) from commit [`74fe931`](https://github.com/Fabricators-of-Create/Porting-Lib/commit/74fe93105b83775d7e2352998ec72e1b8307b2e3).

The [`bf1` release](https://github.com/Blockfield/porting-lib/releases/tag/bf1) contains the modified `porting_lib_loot-3.1.0-beta.90+1.21.1-bf1.jar`. Its [build recipe](https://github.com/Blockfield/porting-lib/blob/bf1/scripts/patch.py) validates the input by SHA-512 and [patches](https://github.com/Blockfield/porting-lib/blob/bf1/scripts/PatchPortingLib.java) only `PortingLibLoot.class` to detach the empty `porting_lib:global_loot_modifier_serializers` registry from the root registry. The recipe verifies that the contents of the remaining JAR entries are unchanged.

Both JARs are covered by Porting Lib's [GNU LGPL version 2.1 or later (LGPL-2.1-or-later)](COPYING.LESSER). The repository's [Blockfield notice](LICENSE) covers its original material.

## Developer checks

Install Python 3.12+, Node.js 22 and Just 1.57.0 on Linux or Windows. Quality tools stay in the project cache.

```sh
just setup
just check
just format
```

`just --list` lists supported build and application commands.

Условия использования: [LICENSE](LICENSE).
