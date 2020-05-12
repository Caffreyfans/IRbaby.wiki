## MQTT
目前只支持空调类电器 MQTT 控制
### 模式控制
```
topic: /IRbaby/${MAC}/set/${file_name}/mode
payload: auto (auto, cool, heat, fan, dry, off)
```
### 模式状态
```
topic: /IRbaby/${MAC}/state/${file_name}/mode
```
### 温度控制
```
topic: /IRbaby/${MAC}/set/${file_name}/temperature
payload: 0 (0 表示 16 度，14 表示 30 度，设置范围内的数值，步长为 1)
```
### 温度状态
```
topic: /IRbaby/${MAC}/state/${file_name}/temperature
```
### 风速控制
```
topic: /IRbaby/${MAC}/set/${file_name}/fan
payload: 0 (0：自动，1：低速，2：中速，3：高速)
```
### 风速状态
```
topic: /IRbaby/${MAC}/state/${file_name}/fan
```
## UDP
## `port: 4210`
### OTA 升级
```json
{
    "cmd": "ota",
    "params": {
    "url": "http:irbaby.caffreyfans.top/latest/IRbaby.bin"
    }
}
```
### 恢复出厂设置
```json
{
    "cmd": "reset",
    "params": {}
}
```
### 空调控制
```json
{
    "cmd": "send",
    "params": {
        "file": "${file_name}",
        "status": {
            "power": 1,
            "temperature": 0,
            "mode": 0,
            "swing": 0,
            "direction": 0,
            "speed": 0
        }
    }
}