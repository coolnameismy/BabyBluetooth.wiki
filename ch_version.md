
##v0.2 

-	1:添加peripheral连接失败和连接断开连接的委托
-	2:现在begin()链式方法可以初始化后直接执行，不必等待PoweredOn状态。
-	3:修改channel委托方法又xxxOnChannel改为AtChannel


````objc

	//之前
    baby = [BabyBluetooth shareBabyBluetooth];
    //...设置委托
    //因为蓝牙设备打开需要时间，所以只有监听到蓝牙设备状态打开后才能安全的使用蓝牙
    [baby setBlockOnCentralManagerDidUpdateState:^(CBCentralManager *central) {
        if (central.state == CBCentralManagerStatePoweredOn) {
            //扫描设备 
            baby.scanForPeripherals().begin();
        }
    }];

	//现在
	baby = [BabyBluetooth shareBabyBluetooth];
	//...设置委托
	//设置委托后直接可以使用，无需等待CBCentralManagerStatePoweredOn状态。
	baby.scanForPeripherals().begin();

```` 
更新日期：2015/09/12

##v0.1 
1：完成BlayBluetooch蓝牙基本操作功能
2：链式蓝牙操作方法
3：channel切换委托回叫

更新日期：2015/09/06
