![](https://raw.githubusercontent.com/ActionNerd/node-L3GD20/master/images/IMU%20DATA%20BUFFER.jpg)
Dependent on read interval and motion of IMU, data buffer will vary.  Stationary, and at 100ms read interval, you see a change in the data buffer once for every 10 or 15 reads.

This data was collected on a stationary L3GD20 gyro.  As you can see, there is a lot of sensor instability.  It's the purpose of filtering and signal processing to get this data down to a workable form.  I intend to add in an option for a Kalman filter or a complementary filter to make the gyro data usable.