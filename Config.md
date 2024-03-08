```python
All_char = {'Server1': 'CHAR1', 
            'Server2': 'CHAR2'}
```
Dictionary with char characters bots, where keys are server names and values are char.

```python
Default_char = 'CHAR'
```
Default char, enabled for servers that are not in All_char (IF THE SERVER IS NOT IN All_char, THE BOT WILL NOT SEND MESSAGES IN IT ON ITS OWN)

```python
Chats_servers = {'Server1': 'chat_id1', 
            'Server2': 'chat_id2'}
```
A dictionary with Discord server names and their channels represented as IDs where the bot will communicate.

```python
Max_message = 5
```
The maximum packet size of messages, upon reaching which the bot will send messages to Characterai


