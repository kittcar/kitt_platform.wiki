### Issues with ROS Param Server
With the code from [victoria_platform](https://github.com/victoriarobotics/victoria_platform), the teensy would get blocked on trying to retrieve a ros param from the ros parameter server. In victoria's code, a helper class called `RosParamHelper` was used to simplify obtaining default values when the parameter did not exist in the parameter server. One possibility is that some library could be interfering with obtaining the ros parameter. This theory was not tested, and there's currently no evidence to support it.

The entire code was then deleted, and the `*.ino` file was modified to contain only a single subscriber and a single publisher. This code ran without problems. Then, an attempt was made to obtain a single param from the ros param server, in the following way.
```
void loop()
{
  int tmp = 9999;
  ros_nh.getParam("tmp_param", &tmp)
  param_msg.data = tmp;
  delay(1000);
}
```

The param_msg was then published onto another debug topic. Inspecting that, it looked like the `getParam()` did not succeed - the published debug topic displayed 9999.

The code was then modified to 
```
void loop()
{
  int tmp = 0;
  if (ros_nh.getParam("tmp_param", &tmp))
  {
    param_msg.data = tmp;
  }
  else
  {
    param_msg.data = 9999;
  }
  delay(1000);
}
```

This seemed to work - the debug topic showed the correct param value, as set in the ros param server.
However, the node would start complaining of "lost sync" after a few seconds of the node running.

It was then noted that we were trying to retrieve the param in the `loop()`, and hence, the param was being requested every 1 second (since there was a `delay(1000);`. The thought was then that the ros param server might not be designed to be polled too frequently. Besides, parameters are not going to keep changing. So we decided to move the param request into the `setup()` so that it could be requested once, and hence prevent over-polling the ros param server.

The code was then changed to 
```
void setup()
{
...
  int tmp = 0;
  if (ros_nh.getParam("tmp_param", &tmp))
  {
    param_msg.data = tmp;
  }
  else
  {
    param_msg.data = 9999;
  }
...
}
```

With the above code, the teensy correctly obtained the param from the ros param server, ran for more than an hour, after which the node was stopped manually.
#### Obtaining floating point parameters
When trying to retrieve float params from the param server, it is to be ensured that the param set in the server is actually a float. `getParam()` will return `false` if the param was set as an integer.

For example, let's say we want a parameter `/max_speed`.
Using the command line, we do
```
rosparam set /max_speed 100
```
Then, let's say we have a block of code in our ros node as follows,
```
float max_speed;
...
void setup()
{
    bool gotParam = ros_nh.getParam("/max_speed", &max_speed);
}
...
```

In the above case, `getParam` will always be `false`.

In order for the `getParam()` call to succeed, the parameter should be explicitly set as a `float`, as follows.
```
rosparam set /max_speed 100.0
```