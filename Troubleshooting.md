В процессе работы я столкнулся некоторыми неприятностями. Здесь будет их краткий список и как можно их починить

* Я пользуюсь оболочкой fish, а не bash и не вижу некоторых команд. Решение - использовать bash. К сожаленю, в fish нет пока привязок для ROS

* При попытке собрать проект командой `catkin_make` вылетает ошибка вида
> cannot find package catkin_pkg  
> make sure catkin_pkg is installed and up-to date and in your $PYTHONPATH  
 
    Решение - ROS берет пакеты для питона из /opt/ros/indigo/lib/python2.7/dist-packages  
    А менеджер пакетов ставит их в /usr/lib/python2.7/dist-packages  

    Добавьте второй путь в PYTHONPATH и ошибка должна исчезнуть

* Ошибки вида `undefined reference to ros::init(...) ...` при явно прописанной зависимости roscpp в манифесте и CMakeLists.txt  
Решение - CMake ищет зависимости в каком-то странном порядке, напишите их в одном блоке find_package() и тогда с большой вероятностью проблема исчезнет. В моем случае, кусок моего CMakeLists.txt про зависимости выглядел вот так:

> find_package(catkin REQUIRED COMPONENTS roscpp)  
> find_package(catkin REQUIRED COMPONENTS image_transport)  
> find_package(catkin REQUIRED COMPONENTS sensor_msgs)  
> find_package(catkin REQUIRED COMPONENTS std_msgs)  
> find_package(catkin REQUIRED COMPONENTS cv_bridge)  
  
Переписав его в виде:  
> find_package(catkin REQUIRED COMPONENTS roscpp image_transport sensor_msgs std_msgs cv_bridge)  

Проблема исчезла

