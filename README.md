# 🌡️ IoT-Based Temperature Monitoring System (ESP32)

## 📌 Project Overview

This project is an IoT-based temperature monitoring system using ESP32 that collects real-time temperature data and uploads it to the cloud for remote monitoring.

---

## 🎯 Objective

To monitor temperature remotely using IoT technology and provide real-time updates via cloud platforms.

---

## 🛠️ Components Used

* ESP32 Microcontroller
* Temperature Sensor (DHT11 / DHT22 / LM35)
* Jumper Wires
* Breadboard

---

## ⚙️ Working Principle

* Temperature sensor reads environmental temperature
* ESP32 processes the data
* Data is sent to cloud using Wi-Fi
* User can monitor temperature remotely via dashboard or mobile

---

## 💻 Code

```cpp
#include <WiFi.h>
#include <DHT.h>

#define DHTPIN 4
#define DHTTYPE DHT11

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  dht.begin();

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }
  Serial.println("Connected!");
}

void loop() {
  float temp = dht.readTemperature();

  if (isnan(temp)) {
    Serial.println("Failed to read sensor!");
    return;
  }

  Serial.print("Temperature: ");
  Serial.println(temp);

  delay(2000);
}
```

---

## 📊 Output

* Real-time temperature displayed in Serial Monitor
* Data can be sent to IoT platforms like Blynk / ThingSpeak

---

## 🖼️ Project Images
![Uploading image.png…]()


---

## 🚀 Features

* Real-time monitoring
* Wireless data transmission (Wi-Fi)
* Remote access
* Low-cost IoT solution

---

## 📈 Future Improvements

* Add humidity monitoring
* Mobile app integration
* Alert system (SMS/Email)
* Data visualization dashboard

---

## 🎓 Learning Outcomes

* ESP32 programming
* IoT communication (Wi-Fi)
* Sensor interfacing
* Cloud integration basics

---

## 📄 License

Open-source under MIT License.
