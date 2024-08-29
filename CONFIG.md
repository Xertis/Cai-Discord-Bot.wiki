▎DATA
В секции DATA описаны все сервера, которые подключены к боту, каждый сервер имеет следующие параметры:

- char: идентификатор персонажа.
- cai_chat: идентификатор чата CAI.
- discord_chat: идентификатор Discord чата.

▎Пример конфигурации
```python
DATA = {
    "MY_SERVER": {
        "char": "CHAR1",
        "cai_chat": "CHAT1",
        "discord_chat": "DCHAT1"
    }
}
```

▎DEFAULT
Значения по умолчанию для параметров char и cai_chat:
```python
DEFAULT = {
    "char": "CHAR",
    "cai_chat": "CHAT"
}
```

▎Токены и параметры
Необходимо указать токены для работы с API:

- DIS_TOKEN: токен для Discord.
- CAI_TOKEN: токен для CAI.
- DIS_PREFIX: префикс команд для Discord.
- TARGET_WORDS: список целевых слов, которые будут цензурироваться.
- MAX_MESSAGES: максимальное количество сообщений в одной упаковке.
```python
DIS_TOKEN = "YOUR_DISCORD_TOKEN"
CAI_TOKEN = "YOUR_CAI_TOKEN"
DIS_PREFIX = ">>"
TARGET_WORDS = ['A', 'B', 'C', 'A', 'B', 'C', 'A', 'B', 'C', 'A']
MAX_MESSAGES = 15
```