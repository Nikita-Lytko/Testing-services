# Проект

Автоматизированные тесты для веб и мобильного приложения.

## Описание 

Автотесты:

- Веб-сайт RU Википедии (https://ru.wikipedia.org).
- Мобильное приложение Википедия для Android (org.wikipedia).

## Стек 

- Язык: Java 21.
- Сборщик: Maven.
- Фреймворк для тестирования: TestNG.
- Тестирование веб-сайта: Selenium WebDriver, WebDriverManager, Google Chrome.
- Тестирование мобильного приложения: Appium Java Client, Appium Server, Android Emulator (AVD, Android OS).


## Тестирование веб приложения

### Требования 

- JDK 21.
- Maven (3.x).
- Google Chrome.
- Доступ в интернет.

### Запуск тестов

1. Клонировать репозиторий и перейти в него.
2. Собрать проект и запустить тесты веб-сайта командой:

```bash
mvn test -Dtest=WikiWebTests
```


## Тестирование мобильного приложения

### Требования

- JDK 21 (важна именно 21+ версия Java).
- Maven.
- Node.js (для установки Appium).
- Драйвер uiautomator2 для Appium.
- Android Studio (эмулятор).
- Запущенный эмулятор Android-устройства (AVD).
- Установленое приложение Wikipedia для Android.
- Запущенный Appium Server.
- Доступ в интернет.

### Подготовка Android-окружения

1. Установить Android Studio.
2. Через Device Manager создать эмулятор устройства.
3. Запустить эмулятор.
4. Установить Appium (`npm install -g appium` и драйвер UiAutomator2 (`appium driver install uiautomator2`).
5. Скачать APK Wikipedia и установить (`adb install /path/to/file.apk`).

### Запуск тестов

1. Клонировать репозиторий и перейти в него.
2. Запустить Appium Server (командой `appium`).
3. Собрать проект и запустить тесты веб-сайта командой:

```bash
mvn test -Dtest=WikiMobileTests
```