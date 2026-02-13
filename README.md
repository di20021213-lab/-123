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
GET /_cluster/health?pretty <img width="759" height="346" alt="image" src="https://github.com/user-attachments/assets/b53117ad-1485-4e75-ab33-a7d2079d1e82" />

# Задание 3. Logstash

Установка nginx.

sudo apt install nginx
Установка logstash.

sudo apt install ./logstash-8.12.2-amd64.deb 
Создать файл конфигурации по адресу /etc/logstash/conf.d/logstash.conf.

Далее настроить поставку access-лога nginx в elasticsearch:

# Читаем файл
input {
  file {
    path => ["/var/log/nginx/access.log"]
    start_position => "beginning"
  }
}
# Извлекаем данные из событий
filter {
  grok {
    match => { "message" => "\[%{TIMESTAMP_ISO8601:timestamp}\]\[%{DATA:severity}%{SPACE}\]\[%{DATA:source}%{SPACE}\]%{SPACE}%{GREEDYDATA:message}" }
    overwrite => [ "message" ]
  }
}
# Сохраняем все в Elasticsearch
output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "nginx-logs-%{+YYYY.MM}"
  }
}

Запуск службы logstash.

sudo systemctl daemon-reload  
sudo systemctl enable logstash.service   
sudo systemctl start logstash.service  
sudo systemctl status logstash.service
Создать данные для просмотра в kibana.
Маршрут: Management > stack management > kibana > data view > Create data view!
<img width="821" height="337" alt="image" src="https://github.com/user-attachments/assets/27dca1f9-98fc-4bc4-a9fc-22ac4e1972da" />
<img width="822" height="336" alt="image" src="https://github.com/user-attachments/assets/38dcf6dc-89b8-466c-864d-e620b9827674" />
<img width="822" height="361" alt="image" src="https://github.com/user-attachments/assets/004e847a-a26a-4538-9da5-1af205962676" />
# Задание 4. Filebeat.

Установка и настройка filebeat.
sudo apt install ./filebeat-8.12.2-amd64.deb  
Разрешаем обработку логов Nginx:

mv /etc/filebeat/modules.d/nginx.yml.disabled /etc/filebeat/modules.d/nginx.yml
Приводим содержимое файла /etc/filebeat/modules.d/nginx.yml к виду:

- module: nginx
  # Access logs
  access:
    enabled: true

    # Set custom paths for the log files. If left empty,
    # Filebeat will choose the paths depending on your OS.
    var.paths: ["/var/log/nginx/access.log"]

  # Error logs
  error:
    enabled: true

    # Set custom paths for the log files. If left empty,
    # Filebeat will choose the paths depending on your OS.
    var.paths: ["/var/log/nginx/error.log"]

  # Ingress-nginx controller logs. This is disabled by default. It could be used in Kubernetes environments to parse ingress-nginx logs
  ingress_controller:
    enabled: false
Файл /etc/filebeat/filebeat.yml приводим к виду: filebeat.yml

Убеждаемся, что в конфигурационном файле нет ошибок:

filebeat test config -c /etc/filebeat/filebeat.yml
Получаем вывод

Config OK
Запускаем службу filebeat

sudo systemctl enable filebeat
sudo systemctl start filebeat
Установка и настройка Logstash
Для удобства отладки предлагаю разделить конфигурационный файл logstash на три части.
Создаём файл /etc/logstash/conf.d/input-beats.conf.

input {
  beats {
    port => 5044
  }
}
Создаём файл /etc/logstash/conf.d/output-elasticsearch.conf.

output {
  elasticsearch {
    hosts => ["localhost:9200"]
#    manage-template => false
    index => "nginx-filebeat-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
Создаём файл /etc/logstash/conf.d/filter-nginx.conf.

filter {
  if [event][dataset] == "nginx.access" {
    grok {
      match => [ "message" , "%{IPORHOST:clientip} %{USER:ident} %{USER:auth} \[%{HTTPDATE:timestamp}\] \"(?:%{WORD:verb} %{NOTSPACE:request}(?: HTTP/%{NUMBER:httpversion})?|%{DATA:rawrequest})\" %{NUMBER:response} (?:%{NUMBER:bytes}|-) %{QS:referrer} %{QS:user_agent}"]
      overwrite => [ "message" ]
    }
    mutate {
      convert => ["response", "integer"]
      convert => ["bytes", "integer"]
      convert => ["responsetime", "float"]
    }
    date {
      match => [ "timestamp" , "dd/MMM/YYYY:HH:mm:ss Z" ]
      remove_field => [ "timestamp" ]
    }
  }
}
Запускаем службу logstash.

sudo systemctl enable logstash
sudo systemctl start logstash
Проверяем, что logstash слушает порт 5044.

sudo netstat -tulpn | grep 5044
Смотрим, что получает kibana.
<img width="1351" height="636" alt="image" src="https://github.com/user-attachments/assets/2e831f3f-1de7-4997-9997-d1ed1e87f1f7" />
<img width="1469" height="661" alt="image" src="https://github.com/user-attachments/assets/e53078c1-62b3-4547-94f2-3c818b88a67f" />
<img width="1443" height="361" alt="image" src="https://github.com/user-attachments/assets/c96b8b60-4288-4576-91ec-6450cfd04248" />
Для отладки удобно использовать следующие журналы.
Журнал Filebeat на сервере с nginx:
sudo journalctl -ru filebeat.service
Журнал Logstash на сервере Logstash:
sudo journalctl -ru logstash.service
Также в конфигурационный файл Logstash можно добавить вывод в консоль:
stdout { codec => rubydebug }
