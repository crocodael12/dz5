# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

### initialize

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":42,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"client","version":"1"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":42,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### notifications/initialized

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ: HTTP 202 Accepted, content-length: 0.

### tools/list

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":14,"method":"tools/list"}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":14,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### tools/call

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":88,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":88,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В inputSchema поле properties пустое, поэтому инструмент не требует аргументов и передаётся "arguments": {}.

## 6. Поиск аудитории на localhost

### Вывод тестов

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Список инструментов после регистрации

Повторный запрос tools/list вернул:

```json
{"jsonrpc":"2.0","id":14,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Вызов orbit

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### Вызов ORBIT

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ


### Команды сборки и запуска

```bash
docker build -t hw5-mcp .
docker run -d --name hw5-container -p 127.0.0.1:8000:8000 hw5-mcp
```

### docker ps

```text
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                      NAMES
c9d48dafd021   hw5-mcp   "python server.py --…"   12 seconds ago   Up 12 seconds   127.0.0.1:8000->8000/tcp   hw5-container
```

### tools/list

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":14,"method":"tools/list"}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":14,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### tools/call

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```



## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
