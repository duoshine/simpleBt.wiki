### 简单使用
项目根 build.gradle 添加

	allprojects {
		repositories {
			...
			maven { url 'https://www.jitpack.io' }
		}
	}
app的 build.gradle添加

	dependencies {
	   implementation 'com.github.duoshine:simpleBt:2.2.7'
	}

- 初始化
> BluetoothBLeClass mBLE = BluetoothBLeClass.getInstane(MainActivity.this, service_uuid, notifi_uuid, write_uuid);

- 扫描蓝牙
> mBLE.startScanDevices(true);
- 连接蓝牙  mac地址在扫描到的device中可以通过device.getAddress()获取到
> mBLE.connect(mac地址);


- 详细使用步骤移步 [如何使用](https://github.com/duoshine/simpleBt/wiki/%E6%B7%BB%E5%8A%A0%E4%BE%9D%E8%B5%96)