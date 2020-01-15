# Sensor
## iOS Permission
- Device gyro motion was disabled by default since iOS 12.2, and can only be enabled programmatically after iOS 13+
- View360 automatically checks that sensor permission is granted when the instance is created(non-iOS) and when entering VR(iOS)