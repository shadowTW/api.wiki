URL: https://undefined.rip/api/corleone/<user_id>

Responses: 
```json
{"succes":"{'_id': ObjectId('632da554e6ad42bbb3f387d7'), 'id': 983025212796842144, 'name': 'shadow lord', 'tags': '5602', 'baneveryone': 14, 'deleteallchannels': 13, 'deleteallroles': 5, 'deleteallemojis': 3, 'disabledcommunity': 3, 'createmasschannels': 10, 'createmassroles': 8, 'role': 'YouTuber'}"}
```
Example how to use it:
```py
response = response.get("https://undefined.rip/api/corleone/983025212796842144")
url = response.json()['succes']
print(f"{url['name']} + {url['id']}")
```