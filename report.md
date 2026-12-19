# Отчет по ДЗ 5

Я нарешала на 10

## 4. Готовый инструмент на localhost

- `initialize`:
  ```powershell
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}' | curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data-binary '@-'
  ```
  Ответ:
  ```text
  HTTP/1.1 200 OK
  date: Sat, 19 Dec 2026 20:35:44 GMT
  server: uvicorn
  content-type: application/json
  content-length: 275

  {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
  ```
- `notifications/initialized`:
  ```powershell
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' | curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
  ```
  HTTP-статус: `202 Accepted`
  ```text
  HTTP/1.1 202 Accepted
  date: Sat, 19 Dec 2026 20:37:28 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0
  ```
- `tools/list`:
  ```powershell
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
  ```
  Ответ:
  ```json
  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
  ```
- `tools/call`:
  ```powershell
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' | curl.exe -s -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
  ```
  Ответ:
  ```text
  HTTP/1.1 200 OK
  date: Sat, 19 Dec 2026 20:41:01 GMT
  server: uvicorn
  content-type: application/json
  content-length: 131

  {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
  ```
- На что я посмотрела в `inputSchema`, чтобы выбрать аргументы: у `ping` поле `properties` пустое (`{}`), обязательных параметров нет, поэтому инструмент вызывается без аргументов (`"arguments":{}`).

## 6. Поиск аудитории на localhost

- Вывод тестов:
  ```text
  ....
  ----------------------------------------------------------------------
  Ran 4 tests in 0.002s

  OK
  ```
- Список инструментов после регистрации поиска:
  ```json
  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
  ```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
  - `orbit`:
    ```powershell
    '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
    ```
    ```text
    HTTP/1.1 200 OK
    date: Sat, 19 Dec 2026 20:05:19 GMT
    server: uvicorn
    content-type: application/json
    content-length: 135

    {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
    ```
  - `ORBIT`:
    ```powershell
    '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' | curl.exe -s -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
    ```
    ```text
    HTTP/1.1 200 OK
    date: Sat, 19 Dec 2026 20:41:01 GMT
    server: uvicorn
    content-type: application/json
    content-length: 175

    {"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
    ```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
  ```powershell
  docker build -t club-mcp .
  docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
  ```
- Вывод одного сеанса на ВМ (локальный Docker): `docker ps`, список инструментов и вызов поиска с результатом:
  ```text
  PS C:\Users\user\Downloads\Log_i-main-improved\mcp_server\starter> docker ps
  CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
  0e4eb7ac2d8d   club-mcp   "python server.py --…"   35 seconds ago   Up 34 seconds   127.0.0.1:8000->8000/tcp   club-mcp

  PS C:\Users\user\Downloads\Log_i-main-improved\mcp_server\starter> '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
  HTTP/1.1 200 OK
  date: Sat, 19 Dec 2026 20:05:12 GMT
  server: uvicorn
  content-type: application/json
  content-length: 767

  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

  PS C:\Users\user\Downloads\Log_i-main-improved\mcp_server\starter> '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data-binary '@-'
  HTTP/1.1 200 OK
  date: Sat, 19 Dec 2026 20:05:19 GMT
  server: uvicorn
  content-type: application/json
  content-length: 135

  {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
  ```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов): VS Code (GitHub Copilot Chat, режим Agent), подключение по Streamable HTTP через `.vscode/mcp.json` к серверу `club-mcp` по адресу `[http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp)`.
- Запись диалога или скриншоты:
  - Вопрос: `В какой аудитории собирается клуб orbit?`
  - Имя вызванного инструмента: `lookup_club_room`
  - Аргументы: `{"club_id": "orbit"}`
  - Результат: `Б-204`
  - Итоговый ответ: `Клуб Orbit собирается в аудитории Б-204.`

![Демонстрация MCP](assistant_demo.png)
