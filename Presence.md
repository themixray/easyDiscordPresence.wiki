## Init
Initialization a presence
```python
edp.presence(clientID)
```
* **clientID** Application client id

Returns **presence**
## Connect
Connnect the presence
```python
presence.connect()
```
Returns **None**
## Disconnect
Disconnnect the presence
```python
presence.disconnect()
```
Returns **None**
## Update
Update the activity
```python
presence.update()
```
Returns **None**
## Activity
Get/set the activity
```python
presence.activity
```
Returns [**Activity**](https://github.com/themixray/easyDiscordPresence/wiki/DiscordSDK#activity)