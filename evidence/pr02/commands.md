# Три команды Linux из этой работы

## 1. `mkdir -p src evidence/pr02`

Назначение: создать каталоги, включая вложенные; `-p` подавляет ошибку, если
каталог уже существует, и создаёт недостающие промежуточные пути.
Результат: `ls -d src evidence/pr02` → `evidence/pr02  src`; повторный запуск
ничего не меняет и не падает.

## 2. `source install/setup.bash`

Назначение: выполнить скрипт текущим шеллом, чтобы его `export` (AMENT_PREFIX_PATH,
PYTHONPATH, PATH) остались в этом терминале и перешли в дочерние процессы.
Результат: после source `ros2 pkg prefix turtle_bringup` печатает
`/home/degradedtomato/robotics_ws/install/turtle_bringup` — пакет из нашего
workspace найден. Без source виден только `/opt/ros/jazzy` или «package not found».

## 3. `colcon build --symlink-install --packages-select turtle_bringup 2>&1 | tee evidence/pr02/build.txt`

Назначение: собрать один пакет и одновременно показать лог в терминале и
сохранить его в файл. `2>&1` переливает stderr в stdout (ошибки colcon идут в
stderr и иначе не попали бы в tee), `| tee` снимает копию потока.
Результат: в терминале и в build.txt —
`Finished <<< turtle_bringup [1.21s] / Summary: 1 package finished [1.30s]`.

# Чем `>` отличается от `|`

`>` — перенаправление потока в ФАЙЛ: stdout предыдущей команды заменяет
содержимое файла (для дозаписи — `>>`), в терминале ничего не видно, дальше
поток не идёт. `colcon build > log.txt` — лог только в файле.
`|` — конвейер в ПРОЦЕСС: stdout левой команды становится stdin правой, файл
не создаётся, обе программы работают одновременно.
`colcon build | tee log.txt` — видно и в терминале, и в файле.
Отсюда связка `2>&1 | tee`: сначала stderr сливается в stdout, затем вся смесь
уходит и в tee, и на экран. С `set -o pipefail` ненулевой код возврата colcon
не теряется за успешным tee.

# Чем `source` отличается от запуска новой программы

`source файл` выполняет строки файла ТЕКУЩИМ шеллом: новых процессов нет,
поэтому изменения переменных и `cd` остаются после завершения скрипта — так
подключают ROS-окружение.
Запуск `./install/setup.bash` или `python3 скрипт` создаёт дочерний процесс:
его `export` живут только в нём и исчезают вместе с ним, родителя не касаются.
Поэтому `ros2 pkg prefix turtle_bringup` без предварительного `source` в этом
же терминале не видит пакет из `install/`: `ros2` CLI — отдельная программа и
окружение своего родителя не меняет.

# Запуск, проверка графа, остановка

Запуск: `ros2 launch turtle_bringup sim.launch.py` (вывод в «Терминал 1» ниже),
окно turtlesim открыто.
Проверка графа: `ros2 node list --no-daemon --spin-time 2` → `/turtlesim`.
Остановка: `Ctrl+C` — launch посылает SIGINT, `process has finished cleanly
[pid 3827]`, turtlesim завершился вместе с launch.

# Почему правильного типа сообщения недостаточно

`ros2 topic pub /cmd_vel` со строго верным `geometry_msgs/msg/Twist` даёт
`Publisher count: 1 / Subscription count: 0` на `/cmd_vel` и `0 / 1` на
`/turtle1/cmd_vel`: DDS сопоставляет участников по полному имени топика и типу.
Тип совпадал, имя — нет, поэтому подписчик turtlesim не получал ничего и
черепаха стояла. Исправление — только имя (сравнение «до / сбой / после» ниже).

# Терминал 1
```
degradedtomato@degradedtomato-BRI-XX:~/robotics_ws$ source install/setup.bash
degradedtomato@degradedtomato-BRI-XX:~/robotics_ws$ export ROS_DOMAIN_ID=16
degradedtomato@degradedtomato-BRI-XX:~/robotics_ws$ ros2 pkg prefix turtle_bringup
/home/degradedtomato/robotics_ws/install/turtle_bringup
degradedtomato@degradedtomato-BRI-XX:~/robotics_ws$ ls "$(ros2 pkg prefix turtle_bringup)/share/turtle_bringup/launch"
__pycache__  sim.launch.py
degradedtomato@degradedtomato-BRI-XX:~/robotics_ws$ ros2 launch turtle_bringup sim.launch.py 
[INFO] [launch]: All log files can be found below /home/degradedtomato/.ros/log/2026-10-12-22-32-38-738697-degradedtomato-BRI-XX-3824
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [turtlesim_node-1]: process started with pid [3827]
[turtlesim_node-1] [INFO] [1791819158.965648215] [turtlesim]: Starting turtlesim with node name /turtlesim
[turtlesim_node-1] [INFO] [1791819158.975617279] [turtlesim]: Spawning turtle [turtle1] at x=[5,544445], y=[5,544445], theta=[0,000000]
^C[WARNING] [launch]: user interrupted with ctrl-c (SIGINT)
[turtlesim_node-1] [INFO] [1791819201.418288508] [rclcpp]: signal_handler(SIGINT/SIGTERM)
[INFO] [turtlesim_node-1]: process has finished cleanly [pid 3827]
```
# Терминал 2
```
degradedtomato@degradedtomato-BRI-XX:~$ export ROS_DOMAIN_ID=16
degradedtomato@degradedtomato-BRI-XX:~$ ros2 node list --no-daemon --spin-time 2
/turtlesim
degradedtomato@degradedtomato-BRI-XX:~$ ros2 node list --no-daemon --spin-time 2
degradedtomato@degradedtomato-BRI-XX:~$
```

# Отправка команды
```
degradedtomato@degradedtomato-BRI-XX:~$ ros2 topic echo /turtle1/pose --once
x: 5.544444561004639
y: 5.544444561004639
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
---
degradedtomato@degradedtomato-BRI-XX:~$ ros2 topic echo /turtle1/pose --once
x: 6.509308815002441
y: 5.796990871429443
theta: 0.5040000081062317
linear_velocity: 0.0
angular_velocity: 0.0
---
```

# Ошибка
```
degradedtomato@degradedtomato-BRI-XX:~$ ros2 topic info /cmd_vel --verbose
Type: geometry_msgs/msg/Twist

Publisher count: 1

Node name: _ros2cli_9426
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: PUBLISHER
GID: 01.0f.7d.93.d2.24.f9.4a.00.00.00.00.00.00.07.03
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite

Subscription count: 0

degradedtomato@degradedtomato-BRI-XX:~$ ros2 topic info /turtle1/cmd_vel --verbose
Type: geometry_msgs/msg/Twist

Publisher count: 0

Subscription count: 1

Node name: turtlesim
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: SUBSCRIPTION
GID: 01.0f.7d.93.7d.23.6f.bb.00.00.00.00.00.00.1d.04
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite
```

# Исправление
```
degradedtomato@degradedtomato-BRI-XX:~$ ros2 topic info /cmd_vel --verbose
Unknown topic '/cmd_vel'
degradedtomato@degradedtomato-BRI-XX:~$ ros2 topic info /turtle1/cmd_vel --verbose
Type: geometry_msgs/msg/Twist

Publisher count: 1

Node name: _ros2cli_9529
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: PUBLISHER
GID: 01.0f.7d.93.39.25.84.24.00.00.00.00.00.00.07.03
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite

Subscription count: 1

Node name: turtlesim
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: SUBSCRIPTION
GID: 01.0f.7d.93.7d.23.6f.bb.00.00.00.00.00.00.1d.04
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite
```