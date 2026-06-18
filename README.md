### первое задание

```bash
# 1 веб-сервер и PostgreSQL
sudo apt update
sudo apt install postgresql postgresql-contrib apache2 -y

# 2 подключение официального репозитория Zabbix 7.0 LTS
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb # с оффициального сайта команды
sudo dpkg -i zabbix-release_latest+ubuntu24.04_all.deb
sudo apt update

# 3 установка компонентов Zabbix
sudo apt install zabbix-server-pgsql zabbix-frontend-php php8.3-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent2 -y

# 4 настройка базы данных в PostgreSQL
sudo -u postgres psql -c "CREATE USER zabbix WITH PASSWORD 'zabbix';"
sudo -u postgres psql -c "CREATE DATABASE zabbix OWNER zabbix;"

# 5 импорт начальной схемы базы данных
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# 6 настройка пароля в конфигурационном файле и запуск служб
sudo sed -i 's/# DBPassword=/DBPassword=zabbix/g' /etc/zabbix/zabbix_server.conf
sudo systemctl restart zabbix-server zabbix-agent2 apache2 postgresql
sudo systemctl enable zabbix-server zabbix-agent2 apache2 postgresql

### второе задание 

# установка Zabbix Agent 2
sudo apt update
sudo apt install zabbix-agent2 -y

# редактирование файла конфига агента
# В файле /etc/zabbix/zabbix_agent2.conf были изменены параметры:
# Server=127.0.0.1 (или IP сервера)
# Hostname=Zabbix server (или уникальное имя хоста)

# перезапуск и проверка службы агента (тут мы молимся)
sudo systemctl restart zabbix-agent2
sudo systemctl status zabbix-agent2
```
