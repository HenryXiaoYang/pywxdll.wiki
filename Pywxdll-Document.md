# `pip install pywxdll`
# pywxdll

一个用于基于hook的微信机器人的Python库

# 开始

## 注意一下

请在这个docker环境下运行：https://github.com/ChisBread/wechat-service/

这个docker只支持x86芯片，arm芯片无法运行

# 简单小例子

```python
import pywxdll

bot = pywxdll.Pywxdll('127.0.0.1', 5555) # 注意需要在docker环境内运行
bot.start() # 开始监听微信信息
print(bot.get_contact_list()) # 获取微信通讯录列表并打印
```

# 如何使用pywxdll

## 开始监听微信消息

监听微信消息，不调用一下的话无法收到消息哦

```python
start(self)
```

例子：

```python
import pywxdll

bot = pywxdll.Pywxdll('127.0.0.1', 5555) # 注意需要在docker环境内运行
bot.start() # 开始监听微信信息
```

## 获取收到的信息

当收到一个消息时，列表```msg_list```中会被加入一个字典。这个字典中存放了收到的消息，以及其他有用的信息。

具体如下：

```
群聊消息：
{'content': '收到的信息', 'id': '20231026225736 这条消息的id', 'id1': 'wxid_12345678900000 发送人的wxid', 'id2': '', 'id3': '', 'srvid': 1, 'time': '2023-10-26 11:45:14', 'type': 1, 'wxid': '12345678900@chatroom 群的群id'}

朋友消息：
{'content': '收到的信息', 'id': '20231026225736 这条消息的id', 'id1': '', 'id2': '', 'id3': '', 'srvid': 1, 'time': '2023-10-26 11:45:14', 'type': 1, 'wxid': 'wxid_12345678900000 发送人的wxid'}
```
例子：
```python
import pywxdll

bot = pywxdll.Pywxdll('127.0.0.1', 5555) # 注意需要在docker环境内运行
bot.start() # 开始监听微信信息

while True:
    if bot.msg_list: # 如果信息列表中有信息
        print(bot.msg_list.pop(0)) # pop并打印
```

## 发送文本消息

```python
send_txt_msg(self, wxid: str, content: str)
```

wxid: 微信号(以wxid_开头)或者群号(以@chatroom结尾)

content: 要发送的文本

返回值: 字典
```python
# 发送成功时返回这个
{'content': 'send txt msg:asm execution succsessed', 'id': '20231027003009', 'receiver': 'CLIENT', 'sender': 'SERVER', 'srvid': 1, 'status': 'SUCCSESSED', 'time': '2023-10-27 11:45:14', 'type': 555}
```
例子：
```python
import pywxdll
bot = pywxdll.Pywxdll('127.0.0.1',5555) # 注意需要在docker环境内运行
bot.start() # 开始监听微信信息

bot.send_txt_msg('12345678900@chatroom','hello,world!') # 把hello,world!发送到群12345678900@chatroom
bot.send_txt_msg('wxid_12345678900000','hello,world!') # 把hello,world!发送到朋友wxid_12345678900000
```