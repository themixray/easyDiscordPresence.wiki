**It's just a documentation!**  
I am not the creator of the discordsdk!
## Activity
### ID
```python
activity.application_id
```
Returns **int**
### Name
```python
activity.name
```
Returns **str**
### State
```python
activity.state
```
Returns **str**
### Details
```python
activity.details
```
Returns **str**
### Timestamps
```python
activity.timestamps
```
Returns **ActivityTimestamps**
### Assets
```python
activity.assets
```
Returns **ActivityAssets**
### Party
```python
activity.party
```
Returns **ActivityParty**
### Secrets
```python
activity.secrets
```
Returns **ActivitySecrets**
### Instance
```python
activity.instance
```
Returns **bool**
## Activity Timestamps
### Start
```python
activity.timestamps.start
```
Returns **int**
### End
```python
activity.timestamps.end
```
Returns **int**
## Activity Assets
### Large image
```python
activity.assets.large_image
```
Returns **str**
### Small image
```python
activity.assets.small_image
```
Returns **str**
### Large text
```python
activity.assets.large_text
```
Returns **str**
### Small text
```python
activity.assets.small_text
```
Returns **str**
## Activity Party
### ID
```python
activity.party.id
```
Returns **str**
### Size
```python
activity.party.size
```
Returns **ActivityPartySize**
## Activity Size
### Max
```python
activity.party.size.max_size
```
Returns **int**
### Current
```python
activity.party.size.current_size
```
Returns **int**
## Activity Secrets
### Match
```python
activity.secrets.match
```
Returns **str**
### Join
```python
activity.secrets.join
```
Returns **str**
### Spectate
```python
activity.secrets.spectate
```
Returns **str**