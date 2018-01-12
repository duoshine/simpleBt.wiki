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
	  compile 'com.github.duoshine:simpleBt:2.2.1'
	}

- 初始化
> BluetoothBLeClass mBLE = BluetoothBLeClass.getInstane(MainActivity.this, service_uuid, notifi_uuid, write_uuid);

- 扫描蓝牙
> mBLE.startScanDevices(true);
- 连接蓝牙  mac地址在扫描到的device中可以通过device.getAddress()获取到
> mBLE.connect(mac地址);

- 详细使用步骤请从[添加依赖]（www.baidu.com）开始按步骤操作一遍
- <h2 id="添加依赖"> www.baidu.com</h2>