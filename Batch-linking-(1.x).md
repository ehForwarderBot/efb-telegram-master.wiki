> Based on version 1.5.3  
> Author: Eana Hufwe

## Requirements
* Enable flag: `multiple_slave_chats`
* Have your Telegram target chat ID, it should looks like `eh_telegram_master.-2147483647`.
* Your ETM bot must be inside the group.

## Steps
Turn off your EFB instance, and restart it with interactive mode.

```python
python3 -i main.py -vv
```

Get the entire list of chat.

```python
chats = []
```

```python
for s in slaves:
    sc = slaves[s].get_chats()
    for i in sc:
        chats.append({
                        "channel_id": slaves[s].channel_id,
                        "channel_name": slaves[s].channel_name,
                        "channel_emoji": slaves[s].channel_emoji,
                        "chat_name": i['name'],
                        "chat_alias": i['alias'],
                        "chat_uid": i['uid'],
                        "type": i['type']
                    })
```

Now use whatever way to filter out the list of chats you want to link, for example I want to link all user chats with "nano" in its name.

```python
fchats = [i for i in chats if "nano" in i['chat_name'] and "user" == i['type'].lower()]
```

Now, link all chats to a Telegram group, say `eh_telegram_master.-2147483647`

```python
from plugins.eh_telegram_master import db
```

```python
for i in fchats:
    db.add_chat_assoc(master_uid="eh_telegram_master.-2147483647", slave_uid="%s.%s" % (i['channel_id'], i['chat_uid']), multiple_slave=True)
```

Now all chats in the list is link to the chosen group. You can turn off this session (usually `^C` will do) and restart EFB in the normal way.


##### Bonus: link all EWS MP
```python
mps = slaves['eh_wechat_slave'].itchat.get_mps()
```

```python
l = []
```

```python
for i in mps:
    l.append("eh_wechat_slave.%s" % slaves['eh_wechat_slave'].get_uid(
        UserName=i['UserName'], 
        NickName=slaves['eh_wechat_slave']._wechat_html_unescape(i['NickName']), 
        alias=slaves['eh_wechat_slave']._wechat_html_unescape(i.get("RemarkName", None)),
        Uin=i.get("Uin", None))
    )
```

```python
from plugins.eh_telegram_master import db
```

```python
for i in l:
    db.add_chat_assoc(master_uid="eh_telegram_master.-2147483647", slave_uid=i, multiple_slave=True)
```