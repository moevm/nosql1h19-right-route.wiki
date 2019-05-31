### Задача:
Требуется реализовать построение маршуртов без левых поворотов и разворотов. 
В качестве источника данных используется [OpenStreetMap](https://www.openstreetmap.org). 
Задача будет реализована в виде мобильного приложения для Android.

### Используемые технологии:
* MongoDB
* Python 3.7
* Flask
* Kotlin

### Состав команды:
* Иванов Дмитрий 6303 
* Ильяшук Данил 6303 

### Развёртывание приложения
- Серверная часть:
    - Создать файл *`config.json`* из файла *`settings/config_example.json`*, заполнив поля “IP” и “port”.
    - Запустить MongoDB (используя стандартные настройки).
    - Установить необходимые python-зависимости из *`requirements.txt`*
    - Запустить файл *`server.py`* из каталога *`source`*, используя команду *`python3.7 server.py`*.
- Android-приложение
    - Выполнить команду *`gradlew assembleDebug`*
    - Apk-файл может быть найден в *`app/build/outputs/apk/app-debug.apk`*

### Screencast
- [https://drive.google.com/file/d/1S_qF8ZBfbweO2GWcNZUhZLefzs_i3mHw/view](https://)