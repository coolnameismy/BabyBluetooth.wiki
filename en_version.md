
##v0.2 

-   1:add block for connectFaild and disconnectToPeripheral
-   2:new begin() method can execute after init， not need to with status of PoweredOn
-   3:rename group of set channel method from xxxOnChannel to xxxAtChannel


````objc

    //v0.1
    baby = [BabyBluetooth shareBabyBluetooth];
    //...setting delegate block of babyBluetooth
    //wait for status of PoweredOn
    [baby setBlockOnCentralManagerDidUpdateState:^(CBCentralManager *central) {
        if (central.state == CBCentralManagerStatePoweredOn) { 
            baby.scanForPeripherals().begin();
        }
    }];

    //v0.2
    baby = [BabyBluetooth shareBabyBluetooth];
    //...setting delegate block of babyBluetooth
    //not need to with status of PoweredOn
    baby.scanForPeripherals().begin();

```` 
update:2015/09/12

##v0.1 
1：complete all BlayBluetooch base function
2：serial of method
3：channel for switch group of block

update:2015/09/06
