Building mobot brain means building the [agent](https://en.wikipedia.org/wiki/Intelligent_agent) that is responsible for:
1. Observing the sensors stream
2. Commanding its actuators

You can build your agent by inheriting from the `Agent` class in `mobot.brain.agent`.
```python
from mobot.brain.agent import Agent
class MyAgent(Agent)
```

# Observing the sensors stream

**Sensors available:** IMU (i.e. `accelerometer` + `magnetometer` + `gyroscope`), & `camera`

To observe a sensor stream you just need to do two things:
1. Register callback for that sensor.
2. Implementing the callback function

## IMU

### accelerometer

To observe accelerometer stream:

```python
from mobot.brain.agent import Agent
class MyAgent(Agent):
  def __init__(self):
    Agent.__init__(self)
    self.accelerometer.register_callback(self.accelerometer_cb)

  def accelerometer_cb(self, a, metadata):
    ## TODO: Implement the callback function
```

In `accelerometer_cb` `a` is a numpy array of size 3 (i.e. [ax, ay, az]), where ax, ay, & az are acceleration in x, y, & z direction respectively.

Check [accelerometer_test.py](https://github.com/mobotx/mobot/blob/master/mobot/mobot/_tests/accelerometer_test.py) for minimal example.

### gyroscope

To observe gyroscope stream:

```python
from mobot.brain.agent import Agent
class MyAgent(Agent):
  def __init__(self):
    Agent.__init__(self)
    self.gyroscope.register_callback(self.gyroscope_cb)

  def gyroscope_cb(self, w, metadata):
    ## TODO: Implement the callback function
```

In `gyroscope_cb` `w` is a numpy array of size 3 (i.e. [wx, wy, wz]), where, wx, wy, & wz are angular velocity in x, y, & z direction respectively.

Check [gyroscope_test.py](https://github.com/mobotx/mobot/blob/master/mobot/mobot/_tests/gyroscope_test.py) for minimal example.

### magnetometer

To observe magnetometer stream:

```python
from mobot.brain.agent import Agent
class MyAgent(Agent):
  def __init__(self):
    Agent.__init__(self)
    self.magnetometer.register_callback(self.magnetometer_cb)

  def magnetometer_cb(self, q, metadata):
    ## TODO: Implement the callback function
```

In `magnetometer_cb` `q` is a numpy array of size 4 (i.e. [qx, qy, qz, qw]), where, qx, qy, qz, & qw represents the orientation  in quaternion.

Check [magnetometer_test.py](https://github.com/mobotx/mobot/blob/master/mobot/mobot/_tests/magnetometer_test.py) for minimal example.

metadata for all the three accelerometer, gyroscope, & magnetometer includes the following attributes:
* vender **(string)**
* version **(float)**
* resolution **(float)**
* max_range **(float)**

## camera

To observe camera stream:

```python
from mobot.brain.agent import Agent
class MyAgent(Agent):
  def __init__(self):
    Agent.__init__(self)
    self.camera.register_callback(self.camera_cb)

  def camera_cb(self, image, metadata):
    ## TODO: Implement the callback function
```

In `camera_cb` `image` is a numpy array of shape (H,W,C), where, H, W, & C are the height, width & channels of the image respectively. Channels are arranged in rgb order.

Check [camera_test.py](https://github.com/mobotx/mobot/blob/master/mobot/mobot/_tests/camera_test.py) for minimal example.

metadata includes the following attributes:
* height **(int32)**
* width **(int32)**
* channels **(int32)**
* color_depth **(int32)**


# Commanding its actuators
> Anything that accepts command is referred here as actuator. It is not necessary for actuator to do something mechanical.

**Actuator available:** `flashlight`, `chassis`

Before commanding an actuator you need to enable it in the `__init__` function.

Now you also need a control thread that will act as the main control loop for your robot.
```python
import threading
from mobot.brain.agent import Agent
from mobot.utils.rate import Rate

class MyAgent(Agent):
    def __init__(self):
        Agent.__init__(self)
        self.control_thread = threading.Thread(target=self.control_thread)

    def on_start(self):
        self.control_thread.start()

    def control_thread(self):
        rate = Rate(30)
        while self.ok():
          ## Main Control loop running at 30 hz  
          rate.sleep()
```

Here `on_start()` function is called by Agent when all the actuators enabled are available and ready for commands.

`Rate` object helps the main control loop to run at a fixed specified frequency.

`ok()` returns False when agent is terminated (i.e. by ctrl+c interrupt).

## flashlight

To enable it call:
```
self.flashlight.enable()
```

Useful methods of `flashlight`:
* `turn_on()`: Turns the flashlight on.
* `turn_off()`: Turns the flashlight off.
* `is_on()`: Returns True if flashlight is on.
* `toggle()`: Will toggle the flashlight

Check [flashlight_test.py](https://github.com/mobotx/mobot/blob/master/mobot/mobot/_tests/flashlight_test.py) for minimal example.

## chassis

To enable it call:
```
self.chassis.enable()
```

Usefull methods of `chassis`:
* `set_cmdvel(v=0, w=0)`: v & w are linear and angular velocity in m/s and rad/sec respectively.

Usefull attributes of `chassis`:
* `bounding_radius`: Bounding radius of the chassis.
* `bounding_height`: Bounding height of the chassis.
* `noload_max_linear_speed`: Maximum linear speed of the chassis at no load condition.
* `noload_max_angular_speed`: Maximum angular speed of the chassis at no load condition.

Check [chassis_test.py](https://github.com/mobotx/mobot/blob/master/mobot/mobot/_tests/chassis_test.py) for minimal example.

Check [Demos](https://github.com/mobotx/mobot/tree/master/demos) for more examples.
