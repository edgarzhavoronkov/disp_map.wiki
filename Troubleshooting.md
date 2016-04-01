В процессе работы я столкнулся некоторыми неприятностями. Здесь будет их краткий список и как можно их починить

* Я пользуюсь оболочкой fish, а не bash и не вижу некоторых команд. Решение - использовать bash. К сожаленю, в fish нет пока привязок для ROS

* При попытке собрать проект командой `catkin_make` вылетает ошибка вида
> cannot find package catkin_pkg  
> make sure catkin_pkg is installed and up-to date and in your $PYTHONPATH 

Решение - ROS берет пакеты для питона из /opt/ros/indigo/lib/python2.7/dist-packages  
А менеджер пакетов ставит их в /usr/lib/python2.7/dist-packages  

Добавьте второй путь в PYTHONPATH и ошибка должна исчезнуть