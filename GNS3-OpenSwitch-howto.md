Ubuntu:  
1) Установить GNS3 (как минимум 1.5.0 версии) Установку можно произвести по вот этой инструкции:  https://gns3.com/discussions/how-to-install-gns3-1-3-7-on-ubu  
Во время установки pip будет жаловаться на доступ к pypi.python.org из-за прокси, все пакеты которые ему нужны придется ставить вручную с помощью `pip install`  
В конце для запуска gns3 нужно сделать `apt-get install python3-pyqt5.qtsvg`  
2) Установить docker  
Все будет запускаться на local server  
3) Добавить образ c7200 через setup wizard  
4) Создать файл quagga.gns3a с начинкой:  
>         {
>           "name": "Quagga",
>           "category": "multilayer_switch",
>           "description": "Quagga routing suite",
>           "vendor_name": "Quagga",
>           "vendor_url": "http://www.nongnu.org/quagga/index.html",
>           "product_name": "Quagga",
>           "registry_version": 3,
>           "status": "experimental",
>           "maintainer": "Savannah Project",
>           "maintainer_email": "quagga-dev@lists.quagga.net",
>           "docker": {
>             "adapters": 8,
>             "image": "ewindisch/quagga:latest",
>             "console_type": "telnet"
>     	    }
>         }

5) Импортировать контейнер в gns3 с помощью кнопки new appliance template  
6) Создать файл ops.gns3a с начинкой:
>     {
>       "name": "OpenSwitch",
>       "category": "multilayer_switch",
>       "description": "OpenSwitch Container Appliance",
>       "vendor_name": "OpenSwitch",
>       "vendor_url": "http://www.openswitch.net/",
>       "product_name": "OpenSwitch",
>       "registry_version": 3,
>       "status": "experimental",
>       "maintainer": "OpenSwitch Team",
>       "maintainer_email": "ops-dev@lists.openswitch.net",
>       "docker": {
>         "adapters": 8,
>         "image": "xschily/openswitch:latest",
>         "console_type": "telnet"
>       }
>     }

(Будет вытаскиваться с hub.docker.com если локально нет образа xschily/openswitch:latest, о том как билдить такой образ см. в конце)  
7) Импортировать контейнер в gns3 с помощью кнопки new appliance template

***

Windows:  
1) Установить GNS3 (как минимум 1.5.0 версии)  
2) Скачать GNS3 VM опять таки версии >= 1.5.0  
3) Импортировать gns3 vm в vmware (желательно) или virtualBox  
4) Добавить gns3vm ресурсов (память + проц)  
Т.к. в windows контейнеры не могут работать, они запускаются на gns3 vm  
5) Настроить gns3 на запуск с GNS3VM  
6) Добавить образ c7200 через setup wizard  
7) Добавить контейнеры для OpenSwitch и квагги (см. шаг 4 и 5 с инструкции для Ubuntu)  

***

Как собрать OpenSwitch docker container для GNS3?  
1) Сбилдить OpenSwitch appliance image: `cd ops-build; make clean; make distclean; make configure appliance; make`  
2) `mkdir ~/ops_to_docker; cp images/openswitch-appliance-image-appliance.tar.gz ~/ops_to_docker/openswitch-appliance-image.tar.gz`  
3) В папке ~/ops_to_docker создать Dockerfile с начинкой:  
>   FROM scratch  
>   ADD openswitch-appliance-image.tar.gz /  
>   # Customizations for GNS3 container environment  
>   RUN  rm -Rf /etc/systemd/system/getty.target.wants/  
>   # This is the configuration partition  
>   VOLUME /var/local  
>   CMD ["/sbin/init"]  

4) Там же запустить команду `docker build -t xschily/openswitch:latest .`  
5) (Опционально) Залить контейнер в hub.docker.com:  
	a) docker login
	b) docker push xschily/openswitch:latest

***

Как подключить девайсы внутри gns3 к внешнему миру:  
на Убунту:  
`apt-get install uml-utilities`  
`tunctl -t tap0`  
`ifconfig tap0 10.1.1.1 netmask 255.255.255.252 up`  
Внутри gns3 добавить девайс cloud - configure - TAP - ввести tap0 и нажать add  
Добавить линк между nio_tap:tap0 от cloud до нужного девайса  
На девайсе назначить адрес 10.1.1.2/30 и поднять интерфейс  
Для опенсвича если соединить cloud:tap0 и OpenSwitch:eth0 то можно получить доступ в webui (соответственно возможность пушить конфиг через REST API)