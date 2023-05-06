```ps1
$ip, $port = '127.0.0.1', 8086
$client = New-Object System.Net.Sockets.TcpClient($ip, $port)
$stream = $client.GetStream()
$reader = New-Object System.IO.StreamReader($stream)
$response
```

```ps1
function Send($ip, $port, $msg)
{
  $msg = [System.Text.Encoding]::UTF8.GetBytes($msg)
  $client = New-Object System.Net.Sockets.TcpClient
  $client.connect($ip, $port)
  $client.GetStream().Write($msg, 0, $msg.Length)
  $client.Close()
}

Send "127.0.0.1" 8086 "MESSAGE"
```