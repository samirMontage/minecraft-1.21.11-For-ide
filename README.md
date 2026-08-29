# My Fabric Mod for Minecraft 1.21.11

A simple Fabric mod template for Minecraft 1.21.11

## Требования

- Java 21 или выше
- IntelliJ IDEA (или другой IDE поддерживающий Gradle)

## Установка и запуск

### 1. Клонируй репозиторий
```bash
git clone https://github.com/yourusername/mymod.git
cd mymod
```

### 2. Открой в IntelliJ IDEA
- File → Open → выбери папку проекта
- Дождись индексации Gradle

### 3. Запусти мод
- Нажми на конфигурацию запуска в верхнем правом углу
- Выбери `runClient`
- Нажми Run (зелёная кнопка воспроизведения)

Minecraft 1.21.11 запустится с твоим модом!

## Структура проекта

```
src/main/
├── java/com/example/mymod/
│   └── MyMod.java           # Основной класс мода
└── resources/
    └── fabric.mod.json       # Конфиг мода
```

## Добавление блоков/предметов

Создай новый класс в папке `src/main/java/com/example/mymod/`:

```java
package com.example.mymod;

import net.minecraft.block.Block;
import net.minecraft.block.Blocks;

public class MyBlocks {
    public static final Block MY_BLOCK = new Block(Block.Settings.copy(Blocks.OAK_WOOD));
}
```

## Сборка мода

```bash
./gradlew build
```

JAR файл будет в папке `build/libs/`

## Лицензия

MIT License
