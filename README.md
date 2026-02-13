Задание 1. Elasticsearch
Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.

Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name.


Установка elasticsearch.

sudo apt install default-jdk -y
sudo apt-get install apt-transport-https -y
sudo apt install ./elasticsearch-8.12.2-amd64.deb -y
sudo apt install –f
Редактирование конфигурационного файла elasticsearch.
sudo nano /etc/elasticsearch/elasticsearch.yml

cluster.name: netology-ES-cluster 
Перечитываем конфиги systemd

sudo systemctl daemon-reload
Запуск службы elasticsearch.

sudo systemctl enable elasticsearch.service
sudo systemctl start elasticsearch.service
sudo systemctl status elasticsearch.service
Проверяем, что сервер запустился.

curl -X GET 'localhost:9200/_cluster/health?pretty'

<img width="806" height="438" alt="image" src="https://github.com/user-attachments/assets/c77dd2ba-d734-4ec5-99f4-af1492e7a330" />
Задание 2. Отправка и получение сообщений
Используя приложенные скрипты, проведите тестовую отправку и получение сообщения. Для отправки сообщений необходимо запустить скрипт producer.py.

Для работы скриптов вам необходимо установить Python версии 3 и библиотеку Pika. Также в скриптах нужно указать IP-адрес машины, на которой запущен RabbitMQ, заменив localhost на нужный IP.

Установка Kibana.

sudo apt install kibana
Настройка.

sudo nano  /etc/kibana/kibana.yml
Перечитать конфиги systemd и запустить службу.

sudo systemctl daemon-reload  
sudo systemctl enable kibana.service  
sudo systemctl start kibana.service  
sudo systemctl status kibana.service  
Подключение.

http://localhost:5601/app/dev_tools#/console
сама кибана: <img width="1278" height="797" alt="image" src="https://github.com/user-attachments/assets/38910470-8064-4004-8e7b-a539d2de92cb" />
