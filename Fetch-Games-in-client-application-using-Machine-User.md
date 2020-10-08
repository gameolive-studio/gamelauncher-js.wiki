

```
var http = require("http");

var options = {
  "method": "GET",
  "hostname": "192.168.0.114",
  "port": "8080",
  "path": "/api/tenant/5f5dd02db40da96623df497b/game?filter%5Bapplication%5D=website&orderBy=&limit=10&offset=0",
  "headers": {
    "content-type": "application/json",
    "client_id": "game-client-app-453ae5df-e0e5-4e23-833b-ddc817b4dadb@5b85cfaa-4cb0-4c7b-ace5-6073f7e49f91.gol",
    "client_secret": "abc1602196902611",
    "operator_id": "5f5dd02db40da96623df497b",
    "cache-control": "no-cache",
    "postman-token": "fef2a3c7-f813-5e3d-30ac-03c2ff3a2fbd"
  }
};

var req = http.request(options, function (res) {
  var chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    var body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.end();
```