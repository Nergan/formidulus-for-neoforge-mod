<!-- Копия. Источник: agent-profile/tree/minecraft/mods/ports/formidulus-for-neoforge-mod/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# Formidulus — инструкции для AI-агентов

NeoForge-порт босса Formidulus на Minecraft 1.21.1. В дереве много сгенерированного Java. Его перевод на Kotlin не меняет поведение: это порт, не переработка механик. Fabric-сборку не добавляй.

## Опыт

Новые уроки — `agent-profile/lessons/inbox/`; постоянные AGENTS свободно не переписывай.

## Скиллы

Сборка/загрузчик: `agent-profile/skills/mc-mod-build/SKILL.md`. Перед багфиксом — ponytail. Версии — из `gradle.properties` этого мода.

## Правила

- Общие правила (поиск, Kotlin, jar, issues, git): `minecraft/mods/AGENTS.md` и `agent-profile/skills/mc-mod-build/SKILL.md`.

CDN: только через `modpacks`; см. `agent-profile/skills/mc-modpack-cdn/SKILL.md`.

## Готово

См. `agent-profile/skills/mc-mod-build/SKILL.md`.

## Локальные инструменты

Kidou/CDN: `agent-profile/skills/mc-modpack-cdn/SKILL.md` и `minecraft/modpacks/AGENTS.md`.

## Проверка мода и сборки

Работа над модом или сборкой заканчивается только после тестов, проверки запуском локального сервера и локального клиента. Сборка jar без этого не считается готовой.

## Modrinth

На Modrinth у каждой пары версии Minecraft и загрузчика одна версия: самая новая. Релиз снимает прежние версии этого слота и ставит на их место текущий jar.

## Craft Anything

См. `agent-profile/skills/craft-anything/SKILL.md`.

Это порт босса, не новая механика. Сгенерированный Java не переводят через осмотр jar. Поиск готового порта идёт раньше. Deep выключен, пока владелец прямо не попросил и лицензия позволяет чтение. Fabric-сборку не добавлять. Код декомпилятора в дерево не вставлять.
