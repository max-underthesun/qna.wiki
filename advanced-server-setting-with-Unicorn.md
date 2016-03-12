advanced server setting with Unicorn
====================================

1. начальная настройка для работы с `Unicorn`
---------------------------------------------
в случае `Passenger` вся настройка происходит на сервере и в самом приложении нет никаких конфигов для него, не ставится никаких дополнительных гемов

при работе с `Unicorn` нужно поставить гем и конфигурационный файл держать непосредственно в приложении

**через `Gemfile` ставим**

     gem 'unicorn'

также в группу `development`добавляем

    gem 'capistrano3-unicorn', require: false

этот гем обеспечивает нас скриптами для управления `Unicorn` и облегчает эту задачу дял пользователя, упрощая для него основные команды

запускаем `bundle`

**редактируем файл `deploy.rb`, задачу "Restart application"**
комментируем старую команду (`execute :touch ...`)
меняем ее на

    invoke 'unicorn:restart'

**в файле `Capfile` добавляем**

    require 'capistrano3/unicorn'


2. конфиг `Unicorn`
-------------------
конфигурационный файл `Unicorn` часто кладется в папку `config`
но при использовании гема `capistrano3-unicorn` для каждой версии деплоя (`production`, `staging` и т.д.) должна быть своя конфигурация

**создаем конфиг в следующей локации: `config/unicorn/production.rb`**
копируем в файл "стандартный вариант" конфигуации

1. *пути*

        # paths
        app_path = "/home/deployer/qna"
        working_directory "#{app_path}/current"
        pid               "#{app_path}/current/tmp/pids/unicorn.pid"

2. *указываем юникс-сокет, который слушает `Unicorn` (в отличие от `Passenger`, который использует протокол TCP/IP, `Unicorn` обменивается информацией на сокетах)*

        # listen
        listen "/tmp/unicorn.qna.sock", backlog: 64

   *рекомендуется помещать сокеты в папку `tmp`, чтобы при перезагрузке старые уничтожались, и добавлять в название сокета имя приложения (здесь "qna"), что в частности позволяет не запутаться при запусе нескольких приложений на одном сервере*

   *опция `backlog` задает "рекомендуемое количество воркеров", которое может запусить `Unicorn`
   по умолчанию это 1024, но в условиях ограниченной памяти лучше остановиться на более скромной цифре (в нашем случае 64)...*

3. *пути для логов `Unicorn`*

        # logging
        stderr_path "log/unicorn.stderr.log"
        stdout_path "log/unicorn.stdout.log"

4. *количество "мастер-процессов"*

        # workers
        worker_processes 2

   *по умолчанию 1, но для многоядерной архитектуры и/или при использовании `Hyper-Threading` можно поставить количество "мастер-процессов" по количеству ядер (физических или виртуальных)*
   *также можно увеличить количество "мастер-процессов" за счет памяти, в этом случае процессы будут выполняться "псевдо-параллельно", но можно будет запустить их в количестве большем, чем количесвто ядер*

5. *конфигурация хуков*

        # use correct Gemfile on restarts
        before_exec do |server|
          ENV['BUNDLE_GEMFILE'] = "#{app_path}/current/Gemfile"
        end

6. *настройка, позволяющая осуществлять "zero-time deploy"*
   *если выставлена в "тру", то "мастер-процесс" перед стартом воркеров загружает приложение с диска в память и дальнейший старт воркеров происходит, благодаря этому гораздо быстрее*

        # preload
        preload_app true

        before_fork do |server, worker|
          # the following is highly recomended for Rails + "preload_app true"
          # as there's no need for the master process to hold a connection
          if defined?(ActiveRecord::Base)
            ActiveRecord::Base.connection.disconnect!
          end

          # Before forking, kill the master process that belongs to the .oldbin PID.
          # This enables 0 downtime deploys.
          old_pid = "#{server.config[:pid]}.oldbin"
          if File.exists?(old_pid) && server.pid != old_pid
            begin
              Process.kill("QUIT", File.read(old_pid).to_i)
            rescue Errno::ENOENT, Errno::ESRCH
              # someone else did our job for us
            end
          end
        end

        after_fork do |server, worker|
          if defined?(ActiveRecord::Base)
            ActiveRecord::Base.establish_connection
          end
        end

3. настройка конфига `Nginx` для работы с `Unicorn`
---------------------------------------------------

подключаемся к серверу
открываем конфиг `Nginx`

    sudo nano /opt/nginx/conf/nginx.conf

в конфигурации `Nginx` также есть строка задающая колечество процессов, но здесь это количество должно строго соответствовать количеству физических ядер, поэтому оставляем `worker_processes 1;`

в блоке `http` комментируем строки относящиеся к `Passenger` (`passenger_root` и `passenger_ruby`)

**нужно настроить `upstream`**
`upstream` - это список `backend` серверов, обрабатывающих запрос и способ подключения к ним
мы будем настраивать в рамках одного сервера и `backend` сервером будет выступать `Unicorn`

перед блоком `server` добавляем

    upstream unicorn {
      server unix:/tmp/unicorn.qna.sock fail_timeout=0;
    }

**в блоке `server`**

1. *комментируем `passenger enabled`*
2. *добавляем опцию*

        client_max_body_size 20M;

   *она не специфична для `Unicorn` и точно также можно ее было добавить и для `Passenger` или при деплое без них обоих (по умолчанию стоит 1Мб)*

3. *для статических файлов пишем:*

        try_files $uri/index.html $uri @unicorn;

4. *для других запросов следующей строкой настраиваем передачу запросов в прокси:*

        location @unicorn {
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header Host $http_host;
          proxy_redirect off;
          proxy_pass http://unicorn;
        }

    сохраняем, выходим

**перезапускаем `Nginx`

    sudo /etc/init.d/nginx restart

если теперь обновить страницу сайта в броузере, то мы получим 502 ошибку, потому что `Passenger` уже отключен, а `Unicorn`еще не запущен

4. делой изменений и запуск `Unicorn`
-------------------------------------

**добавляем изменения в `git` и пушим их на `GitHub`**
(изменения должны быть слиты в `master`)

**деплоим**:

    cap production deploy

`Unicorn` должен автоматически стартовать в процессе деплоя

на этом этапе сайт должен быть снова доступен и функционален

5. установка и настройка `Monit`
--------------------------------

**на сервере**

1. *устанавливаем `monit`*

        sudo apt-get install monit

2. *открываем файл конфигураций*

        sudo nano /etc/monit/monitrc

3. *разкомментируем строки задающие порт, на котором будет запущен веб-интерфейс `monit` и пользователя/пароль для доступа к нему*

        set httpd port ...
        ....
        allow admin: monit

   *в конце файла строчка*

        include /etc/monit/conf.d/*

   (она позволяет нам вынести наши конфигурации для `monit` в отдельный файл)

4. *сохраняем изменения и перезапускаем `monit`*

        sudo service monit restart

5. *переходим к веб интерфейсу `monit` в броузере (по адресу нашего приложения с укзанием заданного нами для `monit` порта), например:*

        5.101.103.241:2812

6. *создаем файл кастомных конфигуаций*

        sudo nano /etc/monit/conf.d/qna

7. *в этот файл копируем следующие конфигурации:*

        ### Nginx ###
        check process nginx with pidfile /opt/nginx/logs/nginx.pid
          start program = "/etc/init.d/nginx start"
          stop program = "/etc/init.d/nginx stop"
          if cpu > 60% for 2 cycles then alert
          if cpu > 80% for 5 cycles then restart
          if memory usage > 80% for 5 cycles then restart
          if failed host 127.0.0.1 port 80 protocol http
            then restart
          if 3 restarts within 5 cycles then timeout
          
        ### Postgresql ###
        check process postgresql
          with pidfile "/var/run/postgresql/9.3-main.pid"
          start program = "/usr/sbin/service postgresql start"
          stop  program = "/usr/sbin/service postgresql stop"
          if failed host localhost port 5432 protocol pgsql then restart
          if cpu > 80% then restart
          if memory usage > 80% for 2 cycles then restart
          if 5 restarts within 5 cycles then timeout

        ### Redis ###
        check process redis-server
            with pidfile "/var/run/redis/redis-server.pid"
            start program = "/etc/init.d/redis-server start"
            stop program = "/etc/init.d/redis-server stop"
            if totalmem > 100 Mb then alert
            if children > 255 for 5 cycles then stop
            if cpu usage > 95% for 3 cycles then restart
            if memory usage > 80% for 5 cycles then restart
            if failed host 127.0.0.1 port 6379 then restart
            if 5 restarts within 5 cycles then timeout

        ### Sidekiq ###
        check process sidekiq
          with pidfile "/home/deployer/qna/shared/tmp/pids/sidekiq.pid"
          start program = "/bin/su - deployer -c 'cd /home/deployer/qna/current && /home/deployer/.rvm/bin/rvm default do bundle exec sidekiq --index 0 --pidfile /home/deployer/qna/shared/tmp/pids/sidekiq.pid --environment production --logfile /home/deployer/qna/shared/log/sidekiq.log --daemon'"
          stop program = "/bin/su - deployer -c 'cd /home/deployer/qna/current && /home/deployer/.rvm/bin/rvm default do bundle exec sidekiqctl stop /home/deployer/qna/shared/tmp/pids/sidekiq.pid 10'"
          if cpu > 80% then restart
          if memory usage > 80% for 2 cycles then restart
          if 3 restarts within 3 cycles then timeout

        ### Sphinx ###
        check process sphinx
          with pidfile "/home/deployer/qna/shared/log/production.sphinx.pid"
          start program = "/bin/su - deployer -c 'cd /home/deployer/qna/current && /home/deployer/.rvm/bin/rvm default do bundle exec rake RAILS_ENV=production ts:start'"
          stop program = "/bin/su - deployer -c 'cd /home/deployer/qna/current && /home/deployer/.rvm/bin/rvm default do bundle exec rake RAILS_ENV=production ts:stop'"
          if cpu > 80% then restart
          if memory usage > 80% for 2 cycles then restart
          if 3 restarts within 3 cycles then timeout

        ### Thin (private_pub) ###
        check process thin
          with pidfile "/home/deployer/qna/shared/tmp/pids/thin.pid"
          start program = "/bin/su - deployer -c 'cd /home/deployer/qna/current && RAILS_ENV=production /home/deployer/.rvm/bin/rvm default do bundle exec thin -C config/private_pub_thin.yml start'"
          stop program = "/bin/su - deployer -c 'cd /home/deployer/qna/current && RAILS_ENV=production /home/deployer/.rvm/bin/rvm default do bundle exec thin -C config/private_pub_thin.yml stop'"
          if cpu > 80% then restart
          if memory usage > 80% for 2 cycles then restart
          if 3 restarts within 3 cycles then timeout

8. *сохраняем, выходим, перезапускаем:*

        sudo service monit restart

9. *если снова зайти в веб-интерфейс (к примеру: 5.101.103.241:2812) - там теперь должны быть видны все перечисленные в конфиге процессы*

10. *для проверки попробуем остановить какой-нибудь процесс, например `Nginx`, для чего на сервере вводим команду*

        sudo /etc/init.d/nginx stop

   *приложение должно быть недоступным, в веб-интерфейсе `Monit` статус процесса должен быть: 'Does not exist', но через промежуток времени указанный в конфигурационном файле (по умолчанию 120 с) процесс должен перезапуститься*

   *можно с локальной машины остановить `sidekiq`*:

        cap production sidekiq:stop

   *веб-интерфейс должен отобразить, что процесса нет (возможно через Ф5) и потом после тайм аута запустить его*

   здесь может произойти следующая коллизия: при попытке остановить `sidekiq` с локальной машины вернется ошибка, о том, что процесс не запущен... либо вернется сообщение о том, что процесс остановлен, но `monit` это не отобразит и процесс не перезапустит... и наоборот будет показывать, что все работает (или все может начаться еще раньше, сразу после запуска `monit` процесс `sidekiq` не будет отображаться как запущенный...)

   такого рода проблемы скорее всего говорят о том, что `capistrano` и `monit` запускают/останавливают разные инстансы процесса... возможное простое решение: смотрим лог запуска процесса при старте его через `capistrano` и редактируем конфиг `monit` в соответсвии с тем `sidekiq.pid`, к которому обращается `capistrano`... сохраняем, выходим, перезапускаем `monit` и все должно заработать как и должно...

6. backup
---------

бэкап настраивается на сервере с помощью гема `backup`, который умеет делать кучу разных вариантов бэкапа с кучи разных БД, но не умеет эти бэкапы потом восстанавливать, чтобы не лишать работы сисадминов

**на сервере в `home` директории пользователя (`deployer`) ставим гем**

    gem install backup

**после установки гем нужно сконфигурировать, мы сконфигурируем бэкап для `PG`, но сначала нужно создать "модель", т.е. по сути отдельный конфиг файл для работы с конкретной БД**

    backup generate:model -t qna_backup --databases='postgresql' --storages='local' --compressor='qzip'

**открываем сгенеренный этой командой конфиг для `PG`**
(в созданной генератором папке `Backup`)

    nano models/qna_backup.rb

**редактируем строки**

    db.name     = "qna_production"
    db.username = "postgres"
    db.password = "your_db_password"
    ...
    # db.socket ....
    # db.skip_tables ...
    # db.only_tables ...

**сохраняем, выходим, делаем проверку синтаксиса конфига:**

    backup check

**проверяем работоспособность бэкапа:**

    backup perform -t qna_backup

если ошибок нет, то все прошло успешно и в домашней директории в `backups/qna_backups/current_data` должен появиться архив базы данных

**чтобы добавить возможность запуска бэкапов по расписанию ставим `whenever`:**

    gem install whenever

**в папке `Backup`**:

    mkdir config
    wheneverize .
    nano config/schedule.rb

**в расписание добавляем задачу**

    every 1.day, at: '4.30 am' do
      command 'backup perform -t qna_backup'
    end

сохраняем, выходим, запускаем:

    whenever --update-crontab

проверяем:

    crontab -l

в задачах должна быть задача ежедневного бэкапа

