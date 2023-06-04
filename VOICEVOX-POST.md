```ps1
$request = Invoke-WebRequest -Method Post "http://localhost:50021/audio_query?text=%E3%81%93%E3%82%93%E3%81%AB%E3%81%A1%E3%81%AF&speaker=1" -Body "" -Headers @{"Content-Type" = "application/json; charset=UTF-8"; "accept" = "application/json"}

[System.Text.Encoding]::UTF8.GetString( [System.Text.Encoding]::GetEncoding("ISO-8859-1").GetBytes($request.Content) )
```