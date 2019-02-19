To pair and connect your Bluetooth device with Raspberry Pi 3 running webOS OSE, use the following commands:

## Power on the Bluetooth adapter

```bash
luna-send -n 1 -f luna://com.webos.service.bluetooth2/adapter/setState '{"powered":true}'
```

**Expected response:**

```bash
{
    "adapterAddress": "00:00:97:1c:c9:3c",
    "returnValue": true
}
```

## Start discovery

```bash
luna-send -n 1 -f luna://com.webos.service.bluetooth2/adapter/startDiscovery '{}'
```

**Expected response:**

```bash
{
    "adapterAddress": "00:00:97:1c:c9:3c",
    "returnValue": true
}
```

## Search your Bluetooth device

In this example, we will use LG HBS700 as a Bluetooth device.

```bash
luna-send -n 1 -f luna://com.webos.service.bluetooth2/device/getStatus '{}' | grep "LG HBS700" -C 10
```

**Expected response:**

```bash
{

    "serviceClasses": [
    ],
    "trusted": false,
    "connectedProfiles": [
    ],
    "pairing": false,
    "rssi": -62,
    "name": "LG HBS700",
    "address": "xx:xx:xx:xx:xx:xx",
    "paired": false,
    "typeOfDevice": "bredr",
    "adapterAddress": "",
    "classOfDevice": 5898764,
    "blocked": false
},
```

## Cancel discovery

```bash
luna-send -n 1 -f luna://com.webos.service.bluetooth2/adapter/cancelDiscovery '{}'
```

**Expected response:**

```bash
{
    "adapterAddress": "00:00:97:1c:c9:3c",
    "returnValue": true
}
```

## Pair your Bluetooth device with the Bluetooth adapter

You must replace `xx:xx:xx:xx:xx:xx` with the `address` value of the device searched above.

```bash
luna-send -i -f luna://com.webos.service.bluetooth2/adapter/pair '{ "address": "xx:xx:xx:xx:xx:xx", "subscribe":true}'
```

**Expected response:**

```bash
{
    "subscribed": false,
    "returnValue": true,
    "request": "endPairing"
}
```

## Connect to your Bluetooth device

You must replace `xx:xx:xx:xx:xx:xx` with the `address` value of the paired device.

```bash
luna-send -i -f luna://com.webos.service.bluetooth2/a2dp/connect '{"address":"xx:xx:xx:xx:xx:xx","subscribe":true}'
```

**Expected response:**

```bash
{
    "subscribed": true,
    "adapterAddress": "00:00:97:1c:c9:3c",
    "returnValue": true
}
```
