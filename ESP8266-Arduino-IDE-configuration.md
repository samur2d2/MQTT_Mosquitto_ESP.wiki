## To use the ESP on Arduino IDE, you gonna need install a new ESP Package. Follow the steps below:

### 1. Open your Arduino IDE application.
### 2. Go to File > Preferences (CTRL + ,).

![image](https://user-images.githubusercontent.com/82621923/194939084-68c48ecc-c545-470e-8a7f-acc6b2cb5f15.png)

###  3. On the Addicional URL.
For ESP8266, paste "http://arduino.esp8266.com/stable/package_esp8266com_index.json".

For ESP32, paste "https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json".

If you want to also add the ESP32 package, just separate them by using a comma.

Exemple: esp32, esp8266

![image](https://user-images.githubusercontent.com/82621923/194939205-8354e099-27d7-455f-984a-7549b276a2f0.png)

If you press the icon on the right, you must to see something like this:

![image](https://user-images.githubusercontent.com/82621923/194940014-eb2e5222-9f65-4611-a315-e0daddf4cc52.png)

### 4. Press the OK button.
### 5. Go to Tools > Board > Boards Manager...

![image](https://user-images.githubusercontent.com/82621923/194938874-434fdbb5-d48b-4652-aefb-a655ff7cec9b.png)

### 6. For:
ESP32, search for esp32 and install the following package (esp32).

![image](https://user-images.githubusercontent.com/82621923/194938543-cd06f5bd-c833-43df-b059-1f54136152b7.png)

ESP8266, search for esp8266 the following package (esp8266)
       
![image](https://user-images.githubusercontent.com/82621923/194938747-88b0f66c-4119-4695-bd26-9d5f2293d366.png)

### 7. Enjoy!