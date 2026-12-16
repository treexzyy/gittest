
# GitLesson
## Цей проєкт створено для навчання
### Можливості проєкту
#### Додаткова інфа

**Жирний текст**
*курсид*
~~Закреслений~~
звичайний текст


1. тег
2. атрибут
3. значение

[Link](https://google.com)

```html
<header>
    <nav>
        <a href="">1 item</a>
        <a href="">2 item</a>
        <a href="">3 item</a>
    </nav>
</header>
# Таблиця

| Тег | Призначення |
| --- | --- |
| h1 | Заголовок 1-го рівня |
| h2 | Заголовок 2-го рівня |
| h3 | Заголовок 3-го рівня |
| h4 | Заголовок 4-го рівня |
| title | заголовок сторінки |




<table>
  <tr>
    <td width="65%" valign="top">
      <h1>⛅ Arduino Weather Station</h1>
      <p>
        <img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white" alt="C++">
        <img src="https://img.shields.io/badge/DHT11-6A5ACD?style=flat" alt="DHT11">
        <img src="https://img.shields.io/badge/LCD_16×2-1E90FF?style=flat" alt="LCD 16x2">
        <img src="https://img.shields.io/badge/Version-1.0.0-lightgrey?style=flat" alt="Version">
        <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="License">
      </p>
      <p>Проєкт метеостанції на базі Arduino, яка вимірює температуру та вологість повітря і відображає дані на LCD-дисплеї.</p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="images/device.png" alt="Arduino Weather Station" width="260">
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>✨ Можливості</h3>
      <ul>
        <li>✅ Вимірювання температури.</li>
        <li>✅ Вимірювання вологості.</li>
        <li>✅ Відображення даних на LCD 16×2.</li>
        <li>✅ Просте та зрозуміле підключення.</li>
      </ul>
      <br>
      <h3>🔌 Схема підключення</h3>
      <p align="center">
        <img src="images/scheme.png" alt="Схема підключення" width="100%">
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Використані компоненти</h3>
      <table>
        <thead>
          <tr>
            <th>Компонент</th>
            <th align="center">Кількість</th>
            <th>Опис</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Arduino Uno</td>
            <td align="center">1</td>
            <td>Мікроконтролер</td>
          </tr>
          <tr>
            <td>DHT11</td>
            <td align="center">1</td>
            <td>Датчик температури і вологості</td>
          </tr>
          <tr>
            <td>LCD 16×2 (I2C)</td>
            <td align="center">1</td>
            <td>Дисплей для виведення даних</td>
          </tr>
          <tr>
            <td>З'єднувальні дроти</td>
            <td align="center">кілька</td>
            <td>Для підключення компонентів</td>
          </tr>
        </tbody>
      </table>
      <br>
      <h3>💻 Приклад коду</h3>

```cpp
#include <DHT.h>
#include <LiquidCrystal_I2C.h>

DHT dht(2, DHT11);
LiquidCrystal_I2C lcd(0x27, 16, 2);

void loop() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  lcd.setCursor(0, 0); lcd.print("T: " + String(t) + " °C");
  lcd.setCursor(0, 1); lcd.print("H: " + String(h) + " %");
  delay(2000);
}