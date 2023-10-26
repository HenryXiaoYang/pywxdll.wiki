# `pip install pywxdll`
# pywxdll

A Python package for wechat dll hook 一个用于微信Dll Hook的Python库

## For start

请在这个docker环境下运行：https://github.com/ChisBread/wechat-service/

## 如何使用

简单例子

```python
import pywxdll

bot = pywxdll.Pywxdll('127.0.0.1', 5555) # 注意需要在docker环境内运行
bot.start() # 开始监听微信信息
print(bot.get_contact_list()) # 获取微信通讯录列表并打印
```

### 获取收到的信息

```python
import pywxdll

bot = pywxdll.Pywxdll('127.0.0.1', 5555) # 注意需要在docker环境内运行
bot.start() # 开始监听微信信息
while True:
    if bot.msg_list: # 如果信息列表中有信息
        print(bot.msg_list.pop(0)) # pop并打印
```

当收到一个消息时，bot.msg_list中会加入一个字典。这个字典中存放了收到的消息，以及其他有用的信息。

具体如下：

```
{'content': '收到的信息', 'id': '20231026225736 这条消息的id', 'id1': 'wxid_12345678900000', 'id2': '', 'id3': '', 'srvid': 1, 'time': '2023-10-26 22:57:36', 'type': 1, 'wxid': '12345678900@chatroom'}
```
