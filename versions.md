##v0.2 2015/09/12
1:添加peripheral连接失败和连接断开连接的委托
2:现在begin()链式方法可以初始化后直接执行，不必等待CBCentralManagerStatePoweredOn状态。
因为在begin()方法执行时会判断状态并直到CBCentralManagerStatePoweredOn状态收到，才会据悉往下执行，整个过程都是异步的。

````objc

	//之前
    baby = [BabyBluetooth shareBabyBluetooth];
    //因为蓝牙设备打开需要时间，所以只有监听到蓝牙设备状态打开后才能安全的使用蓝牙
    [baby setBlockOnCentralManagerDidUpdateState:^(CBCentralManager *central) {
        if (central.state == CBCentralManagerStatePoweredOn) {
            //扫描设备 
            baby.scanForPeripherals().begin();
        }
    }];


	//现在
	baby = [BabyBluetooth shareBabyBluetooth];
	baby.scanForPeripherals().begin();

```` 


##v0.1 2015/09/06
1：完成BlayBluetooch蓝牙基本操作功能
2：链式蓝牙操作方法
3：channel切换委托回叫


