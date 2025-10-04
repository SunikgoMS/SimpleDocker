# Simple Docker

Введение в докер. Разработка простого докер-образа для собственного сервера.

## Contents

1. [Part 1.готовый-докер](#part-1-готовый-докер)
2. [Part 2. операции-с-контейнером](#part-2-операции-с-контейнером)
3. [Part 3. мини-веб-сервер](#part-3-мини-веб-сервер)
1. [Part 4. свой-докер](#part-4-свой-докер)
2. [Part 5. dockle](#part-5-dockle)
3. [Part 6. базовый-docker-compose](#part-6-базовый-docker-compose)


## Part 1. Готовый докер

**== Задание ==**

##### Возьми официальный докер-образ с **nginx** и выкачай его при помощи `docker pull`.
![docker_pull](images/docker_pull.png)
> выкачка докер-образа

##### Проверь наличие докер-образа через `docker images`.
![docker_images](images/docker_images.png)
> Проверка наличия докер-образа

##### Запусти докер-образ через `docker run -d [image_id|repository]`.
![docker_run](images/docker_run.png)
> Запуск докер-образа

##### Проверь, что образ запустился через `docker ps`.
![docker_ps](images/docker_ps.png)
> Проверка запуска докер-образа

##### Посмотри информацию о контейнере через `docker inspect [container_id|container_name]`.
![docker_inspect](images/docker_inspect.png)
> Запуск команды inspect

##### По выводу команды определи и помести в отчёт размер контейнера, список замапленных портов и ip контейнера.
![docker_size](images/docker_size.png)
> В выводе команды docker inspect размер контейнера не указан явно. Однако можно использовать команду docker ps -s, чтобы узнать размер контейнера. 

![docker_ports](images/docker_ports.png)
> Cписок замапленных портов

![docker_ip](images/docker_ip.png)
> ip контейнера

##### Останови докер контейнер через `docker stop [container_id|container_name]`.

![docker_stop](images/docker_stop.png)
> Остановка докер-образа

##### Проверь, что контейнер остановился через `docker ps`.

![docker_stop](images/docker_stop.png)
> Проверка остановки докер-образа

##### Запусти докер с портами 80 и 443 в контейнере, замапленными на такие же порты на локальной машине, через команду *run*.
`docker run -d -p 80:80 -p 443:443 --name my-nginx nginx`

![docker_run_80](images/docker_run_80.png)
> Запуск докера с портами 80 и 443

##### Проверь, что в браузере по адресу *localhost:80* доступна стартовая страница **nginx**.

![docker_local_80](images/docker_local_80.png)
> Приветственная страница **nginx** по адресу *localhost:80* 

##### Перезапусти докер контейнер через `docker restart [container_id|container_name]`.
![docker_restart](images/docker_restart.png)
> Рестарт докера 


##### Проверь любым способом, что контейнер запустился.
![docker_restart](images/docker_restart.png)
> проверка рестарта докера 


## Part 2. Операции с контейнером

Докер-образ и контейнер готовы. Теперь можно покопаться в конфигурации **nginx** и отобразить статус страницы.

**== Задание ==**

##### Прочитай конфигурационный файл *nginx.conf* внутри докер контейнера через команду *exec*.
![doc_exec](images/doc_exec.png)
> *nginx.conf*

##### Создай на локальной машине файл *nginx.conf*.
![nano_conf](images/nano_conf.png)
> Создание на локальной машине файла *nginx.conf*

##### Настрой в нем по пути */status* отдачу страницы статуса сервера **nginx**.
![page_status_conf](images/page_status_conf.png)
> Настройка отдачи страницы статуса сервера **nginx**

##### Скопируй созданный файл *nginx.conf* внутрь докер-образа через команду `docker cp`.
![doc_cp](images/doc_cp.png)
> Настройка отдачи страницы статуса сервера **nginx**

##### Перезапусти **nginx** внутри докер-образа через команду *exec*.
![doc_exec_2](images/doc_exec_2.png)
> Настройка отдачи страницы статуса сервера **nginx**

##### Проверь, что по адресу *localhost:80/status* отдается страничка со статусом сервера **nginx**.
![page_status](images/page_status.png)
> Отдача страницы статуса сервера **nginx**

##### Экспортируй контейнер в файл *container.tar* через команду *export*.
![export_doc](images/export_doc.png)
> Экспорт контейнерa в файл *container.tar* через команду *export*

##### Останови контейнер.
![stop_doc](images/stop_doc.png)
> Остановка контейнера

##### Удали образ через `docker rmi [image_id|repository]`, не удаляя перед этим контейнеры.
![rm_image](images/rm_image.png)
> Удаление образа

##### Удали остановленный контейнер.
![rm_doc](images/rm_doc.png)
> Удаление  контейнера

##### Импортируй контейнер обратно через команду *import*.
![import_cont](images/import_cont.png)
> Импорт контейнера

##### Запусти импортированный контейнер.
![run_cont](images/run_cont.png)
> Запуск импортированного контейнера

##### Проверь, что по адресу *localhost:80/status* отдается страничка со статусом сервера **nginx**.
![local_status](images/local_status.png)
> Страница по адресу *localhost:80/status*

## Part 3. Мини веб-сервер

**== Задание ==**

##### Напиши мини-сервер на **C** и **FastCgi**, который будет возвращать простейшую страничку с надписью `Hello World!`.
![hello_word_c](images/hello_word_c.png)
> мини-сервер на **C**

##### Запусти написанный мини-сервер через *spawn-fcgi* на порту 8080.
![spaun_hello](images/spaun_hello.png)
> Запуск мини-сервера

##### Напиши свой *nginx.conf*, который будет проксировать все запросы с 81 порта на *127.0.0.1:8080*.
![ngnx_conf](images/ngnx_conf.png)
> nginx.conf

##### Проверь, что в браузере по *localhost:81* отдается написанная тобой страничка.
![local_81](images/local_81.png)
> Страница по адресу *localhost:81*

##### Положи файл *nginx.conf* по пути *./nginx/nginx.conf* 
![move_conf](images/move_conf.png)
> Перемещение *nginx.conf* по пути *./nginx/nginx.conf* 

## Part 4. Свой докер

**== Задание ==**

#### Напиши свой докер-образ, который:
##### 1) собирает исходники мини сервера на FastCgi из [Части 3](#part-3-мини-веб-сервер);
##### 2) запускает его на 8080 порту;
##### 3) копирует внутрь образа написанный *./nginx/nginx.conf*;
##### 4) запускает **nginx**.
_![dockerfile](images/dockerfile.png)
> dockerfile

##### Собери написанный докер-образ через `docker build` при этом указав имя и тег.
![build_hello](images/build_hello.png)
> Сборка докер-образа

##### Проверь через `docker images`, что все собралось корректно.
![doc_image_hello](images/doc_image_hello.png)
> Проверка докер-образа

##### Запусти собранный докер-образ с маппингом 81 порта на 80 на локальной машине и маппингом папки *./nginx* внутрь контейнера по адресу, где лежат конфигурационные файлы **nginx**'а (см. [Часть 2](#part-2-операции-с-контейнером)).
![dock_run_server](images/dock_run_server.png)
> Запуск докер-образ

##### Проверь, что по localhost:80 доступна страничка написанного мини сервера.
![local_server](images/local_server.png)
> Проверка страницы

##### Допиши в *./nginx/nginx.conf* проксирование странички */status*, по которой надо отдавать статус сервера **nginx**.
![loc_status](images/loc_status.png)
> Дописание в *./nginx/nginx.conf* проксирование странички */status*

##### Перезапусти докер-образ.
![restart_dock](images/restart_dock.png)
> Перезапусk докер-образ

##### Проверь, что теперь по *localhost:80/status* отдается страничка со статусом **nginx**
![loc_status_server](images/loc_status_server.png)
> *localhost:80/status*

## Part 5. **Dockle**

**== Задание ==**

##### Просканируй образ из предыдущего задания через `dockle [image_id|repository]`.
![dock_mist](images/dock_mist.png)
> Проверка №1

##### Исправь образ так, чтобы при проверке через **dockle** не было ошибок и предупреждений.
![dock_no_mist](images/dock_no_mist.png)
> Итоговая проверка


## Part 6. Базовый **Docker Compose**

**== Задание ==**

 **Поднимаем первый контейнер без маппинга портов**

![dockerfail_6_1](images/dockerfail_6_1.png)
  > Dockerfile
  
![run_6_1](images/run_6_1.png)
  > Запуск первого контейнера


- Поднимаем чистый nginx сервер с маппингои 80 на 8080, а внутри проксируем все на 81.

  ![dockerfile_6_2](images/dockerfile_6_2.png)
  > Dockerfile
  
  ![IP_1_cont](images/IP_1_cont.png)  
   > IP первого контейнера
  
    ![page_status_check](images/page_status_check.png)
  > Проверяем, что все работает

- **Останавливаем все контейнеры**

  ![stop_6](images/stop_6.png)


- **Собираем и запускаем проект с помощью docker-compose build и docker-compose up**
  ![Docker-compos](images/Docker-compos.png)
  - Docker-compose файл
  
      ![nginx_clean](images/nginx_clean.png)
  - nginx конфиг второго контейнра
  
    ![build_up](images/build_up.png)


- **Проверяем, что все работает**

  ![hello_world](images/docker-compose_page_check.png)