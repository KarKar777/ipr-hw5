# ДЗ-5

Карамов Карим Артурович, 263

Сделано на 10 баллов.

## 4 балла

Запустил сервер на `127.0.0.1:8000`. Запросы отправлял из второго терминала.

Сначала отправил `initialize`.

```sh
curl -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -d '{
        "jsonrpc": "2.0",
        "id": 1,
        "method": "initialize",
        "params": {
            "protocolVersion": "2025-11-25",
            "capabilities": {},
            "clientInfo": {"name": "karich", "version": "1.0"}
        }
    }'
```

Получил `200 OK`. Сервер принял версию `2025-11-25`.

Затем сообщил серверу, что клиент готов. У уведомления нет `id`.

```sh
curl -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "method": "notifications/initialized"
    }'
```

Получил `202 Accepted` с пустым телом ответа.

Запросил список инструментов.

```sh
curl -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "tools/list"
    }'
```

Получил `200 OK`. В списке пока был только `ping`.

Вызвал `ping`. В его `inputSchema` поле `properties` пустое, а `required` нет, поэтому передал `"arguments": {}`.

```sh
curl -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "id": 3,
        "method": "tools/call",
        "params": {
            "name": "ping",
            "arguments": {}
        }
    }'
```

Получил `200 OK`. В ответе пришло `pong`, поле `isError` равно `false`.

## 6 баллов

В [tools.py](starter/tools.py) добавил поиск аудитории по `club_id`. В [server.py](starter/server.py) подключил его так же, как `ping`.

```console
$ .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

После перезапуска проверил [список инструментов](send3.sh) и вызвал поиск для [orbit](send5.sh) и [ORBIT](send6.sh). Регистр важен, поэтому клуб нашёлся только в первом случае. Вывод сократил.

```console
$ sh send3.sh
ping, lookup_club_room
$ sh send5.sh
{"content": [{"text": "Б-204", "type": "text"}], "isError": false}
$ sh send6.sh
{"content": [{"text": "Клуб не найден", "type": "text"}], "isError": false}
```

## 8 баллов

На виртуальной машине собрал образ по [Dockerfile](starter/Dockerfile) и запустил сервер в Docker. Команды выполнял из папки `starter`.

```sh
DOCKER_BUILDKIT=0 docker build --network host -t hw5:1 .
docker run -d --name hw5 -p 127.0.0.1:8000:8000 hw5:1
```

Проверил, что контейнер работает и поиск возвращает аудиторию. Вывод сократил.

```console
+ hostname
hw5-vm
+ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                      NAMES
a7b8140a636f   hw5:1     "python server.py --…"   45 seconds ago   Up 44 seconds   127.0.0.1:8000->8000/tcp   hw5
+ sh send3.sh
ping, lookup_club_room
+ sh send5.sh
{"content": [{"text": "Б-204", "type": "text"}], "isError": false}
```

## 10 баллов

Через SSH подключил Codex CLI к серверу на виртуальной машине. В Codex указал адрес `http://127.0.0.1:18000/mcp`.

```sh
ssh -N -p 22254 -L 127.0.0.1:18000:127.0.0.1:8000 root@127.0.0.1
```

**Я** — Где встречается клуб с идентификатором orbit? Проверь через MCP-сервер clubs.

**Вызов из журнала Codex**

```json
{
  "server": "clubs",
  "tool": "lookup_club_room",
  "arguments": {
    "club_id": "orbit"
  },
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Б-204"
      }
    ],
    "structured_content": {
      "result": "Б-204"
    }
  }
}
```

**Codex** — Клуб `orbit` встречается в аудитории **Б-204**. Проверено через MCP-сервер `clubs`.
