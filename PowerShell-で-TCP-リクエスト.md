```ps1
$ip, $port = '127.0.0.1', 8086
$client = New-Object System.Net.Sockets.TcpClient($ip, $port)
$stream = $client.GetStream()
$reader = New-Object System.IO.StreamReader($stream)
$response
```