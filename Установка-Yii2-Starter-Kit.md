Установка Yii2 Starter Kit
Предполагается что вы работает в ОС Windows и у вас уже установлены GIT и OpenServer

перейдите в папку OpenServer\domains

Запустите консоль OpenServer и выполните в ней команды

**composer self-update**

**composer global require "fxp/composer-asset-plugin"**

**git clone https://github.com/trntv/yii2-starter-kit.git**

Скопируйте файл `.env.dist` в `.env` в корневом каталоге проекта.
Проверьте установки приложения в файле `.env` 

- Установка режима отладки и текущего окружения

**YII_DEBUG = true**

**YII_ENV = dev**

- Установка связи с базой данных

DB_DSN = mysql:**host=127.0.0.1**;port=3306;dbname=yii2-starter-kit

DB_USERNAME = root

DB_PASSWORD = password


- Установка urls приложения

FRONTEND_URL = http://yii2-starter-kit.dev

BACKEND_URL = http://backend.yii2-starter-kit.dev

STORAGE_URL = http://storage.yii2-starter-kit.dev

В корневом каталоге приложения запустите команду создания базы данных

**mysqladmin -uroot -ppassword create yii2-starter-kit**

Запустите в консоле эти команды 

**php console/yii app/setup**

**php console/yii message/migrate @common/config/messages/php.php @common/config/messages/db.php**

**php console/yii message/replace-source-language @common/config/messages/php.php ru-RU**

**php console/yii message/replace-source-language @common/config/messages/php.php**

**php console/yii rbac-migrate/create init_roles**

**php console/yii rbac-migrate/up**

Готовые пользователи определенные в системе

Login: webmaster
Password: webmaster

Login: manager
Password: manager

Login: user
Password: user
