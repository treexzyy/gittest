# ⛅ Arduino Weather Station

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![DHT11](https://img.shields.io/badge/DHT11-6A5ACD?style=flat)
![LCD 16x2](https://img.shields.io/badge/LCD_16×2-1E90FF?style=flat)
![Version](https://img.shields.io/badge/Version-1.0.0-lightgrey?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

Проєкт метеостанції на базі Arduino, яка вимірює температуру та вологість повітря і відображає дані на LCD-дисплеї.

---

## ✨ Можливості
* Вимірювання температури повітря в режимі реального часу.
* Вимірювання відносної вологості повітря.
* Зручне відображення показників на дисплеї LCD 16×2.
* Просте та зрозуміле підключення компонентів по шині I2C.

## ⚙️ Використані компоненти

| Компонент | Кількість | Опис |
| :--- | :---: | :--- |
| Arduino Uno | 1 | Мікроконтролер |
| DHT11 | 1 | Датчик температури і вологості |
| LCD 16×2 (I2C) | 1 | Дисплей для виведення даних |
| З'єднувальні дроти | кілька | Для підключення компонентів |

## 🔌 Схема підключення

![Схема підключення](images/scheme.png)

### Таблиця підключення пінів

| Компонент | Пін компонента | Пін Arduino Uno |
| :--- | :---: | :---: |
| **DHT11** | VCC (+) | 5V |
| **DHT11** | DATA (OUT) | D2 |
| **DHT11** | GND (-) | GND |
| **LCD 16×2 (I2C)** | VCC | 5V |
| **LCD 16×2 (I2C)** | GND | GND |
| **LCD 16×2 (I2C)** | SDA | A4 |
| **LCD 16×2 (I2C)** | SCL | A5 |

## 💻 Приклад коду

```cpp
#include <Wire.h>
#include <DHT.h>
#include <LiquidCrystal_I2C.h>

#define DHTPIN 2
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
    dht.begin();
    lcd.init();
    lcd.backlight();
    lcd.setCursor(0, 0);
    lcd.print("Weather Station");
    delay(1500);
    lcd.clear();
}

void loop() {
    float t = dht.readTemperature();
    float h = dht.readHumidity();

    if (isnan(t) || isnan(h)) {
        lcd.setCursor(0, 0);
        lcd.print("Sensor error!");
        return;
    }

    lcd.setCursor(0, 0);
    lcd.print("T: " + String(t, 1) + " C   ");
    lcd.setCursor(0, 1);
    lcd.print("H: " + String(h, 0) + " %   ");

    delay(2000);
}