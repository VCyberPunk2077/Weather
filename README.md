# Weather

Android-приложение для просмотра текущей погоды, прогноза и работы со списком избранных городов.

Проект написан на Kotlin с использованием Jetpack Compose, Clean Architecture, MVI-подхода, Decompose для навигации, Dagger для dependency injection, Retrofit для сетевого слоя и Room для локального хранения данных.

## Возможности

- Поиск городов
- Просмотр текущей погоды
- Просмотр прогноза погоды
- Добавление города в избранное
- Удаление города из избранного
- Локальное хранение избранных городов
- Реактивное обновление UI через Flow
- Навигация между экранами через Decompose

## Стек технологий

- Kotlin
- Jetpack Compose
- Material 3
- Decompose
- MVIKotlin
- Coroutines
- Flow
- Retrofit
- Gson Converter
- Room
- Dagger 2
- KSP
- Glide Compose
- WeatherAPI

## Архитектура

Проект построен по принципам Clean Architecture и разделён на несколько слоёв:

## Инструкции
В файл local.properies укажите ваш API ключ от [weatherapi.com](https://www.weatherapi.com/) в формате

WEATHER_API_KEY = "YOUR_API_KEY"