NOTE: this text assumes that freertps is installed in `~/freertps` .

### STM32F4 talker

First, let's program your STM32F4-Discovery board with the `talker` firmware:

```
cd ~/freertps
make program-talker-stm32f4_disco-metal
```

Then, let's start up a terminal so we can read the STM32F4 console. The text below assumes that your USB-UART cable shows up as `/dev/ttyUSB0`. Depending on the types of USB peripherals plugged into your system, this may be different.

```
cd ~/freertps/utils
bin/console /dev/ttyUSB0
```

If you push the reset button on the STM32F4-Discovery board at this point, you should see many lines of startup text printed by FreeRTPS.

Now, in another console, you can start the ROS2 Listener demo:

```
cd ~/ros2_ws
source install/setup.bash
listener__rmw_opensplice_cpp
```

and you should see "Hello, World" messages printing out in the ROS2 listener demo console. Hooray!

### STM32F4 listener

Now we'll flip the roles of the talker and listener. Let's program the STM32F4-Discovery board with `listener` firmware:

```
cd ~/freertps
make program-listener-stm32f4_disco-metal
```

and let's run the ROS2 talker demo:

```
cd ~/ros2_ws
source install/setup.bash
talker__rmw_opensplice_cpp
```

you should see "Hello, World" messages printing out in the `console` program that is listening to the USB-UART converter that is, in turn, listening to the STM32F4 console (e.g., `stdout` of libc on the STM32). Hooray!