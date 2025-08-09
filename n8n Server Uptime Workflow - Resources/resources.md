## Creating the JSON File

 ```bash 
 if [ -f /tmp/server_status.json ]; 
 then cat /tmp/server_status.json; 
 else echo '{"status":"DOWN", "numberFailed":0}' > /tmp/server_status.json && cat /tmp/server_status.json;
 fi 
 ```
# Server Running BRANCH
## Setting Status UP

```bash
echo '{"status":"UP", "numberFailed":0}' > /tmp/server_status.json
```

## Email Message (SERVER UP)

``` html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f9f9f9;
      margin: 0;
      padding: 0;
    }
    .container {
      background-color: #ffffff;
      max-width: 600px;
      margin: 30px auto;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      overflow: hidden;
    }
    .header {
      background-color: #52c41a;
      color: #ffffff;
      text-align: center;
      padding: 20px;
    }
    .header h1 {
      margin: 0;
      font-size: 22px;
    }
    .content {
      padding: 30px;
      color: #333333;
    }
    .content h2 {
      color: #52c41a;
    }
    .footer {
      background-color: #f1f1f1;
      text-align: center;
      padding: 15px;
      font-size: 12px;
      color: #999999;
    }
    .alert-icon {
      font-size: 40px;
      color: #52c41a;
      margin-bottom: 20px;
    }
    @media only screen and (max-width: 600px) {
      .content {
        padding: 20px;
      }
    }
  </style>
</head>
<body>

<div class="container">
  <div class="header">
    <h1>✅ Server is Back Online</h1>
  </div>
  <div class="content">
    <div class="alert-icon">🟢</div>
    <h2>Good news! Your server is reachable again.</h2>
    <p><strong>Server:</strong> https://magiclogon.xyz</p>
    <p><strong>Time:</strong> {{ $('Schedule Trigger').item.json['Readable time'] }}</p>
    <p>The monitoring system was able to reach your server again. Everything seems to be working correctly now.</p>
  </div>
  <div class="footer">
    This is an automated message from your monitoring system.
  </div>
</div>

</body>
</html>
```

## Telegram Message

``` text
✅ Your server is BACK UP!
🔗 URL: https://magiclogon.xyz
🕒 Time: {{ $('Schedule Trigger').item.json['Readable time'] }}
```

# Server Down BRANCH
## Increment the value of failed attempts

``` bash
echo '{"status":"DOWN", "numberFailed":{{ $('Edit Fields').item.json.numberFailed + 1 }}}' > /tmp/server_status.json
```
## Set Status DOWN

``` bash
echo '{"status":"DOWN", "numberFailed":0}' > /tmp/server_status.json
```
## Email Message
``` html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <style>
      body {
        font-family: Arial, sans-serif;
        background-color: #f9f9f9;
        margin: 0;
        padding: 0;
      }

      .container {
        background-color: #ffffff;
        max-width: 600px;
        margin: 30px auto;
        border-radius: 8px;
        box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        overflow: hidden;
      }

      .header {
        background-color: #ff4d4f;
        color: #ffffff;
        text-align: center;
        padding: 20px;
      }

      .header h1 {
        margin: 0;
        font-size: 22px;
      }

      .content {
        padding: 30px;
        color: #333333;
      }

      .content h2 {
        color: #ff4d4f;
      }

      .footer {
        background-color: #f1f1f1;
        text-align: center;
        padding: 15px;
        font-size: 12px;
        color: #999999;
      }

      .alert-icon {
        font-size: 40px;
        color: #ff4d4f;
        margin-bottom: 20px;
      }

      @media only screen and (max-width: 600px) {
        .content {
          padding: 20px;
        }
      }
    </style>
  </head>
  <body>
    <div class="container">
      <div class="header">
        <h1>🚨 Server Down Alert</h1>
      </div>
      <div class="content">
        <div class="alert-icon">⚠️</div>
        <h2>Oops! Your server is unreachable.</h2>
        <p>
          <strong>Server:</strong> https://magiclogon.xyz
        </p>
        <p>
          <strong>Time:</strong> {{ $('Schedule Trigger').item.json['Readable time'] }}
        </p>
        <p>Unable to reach your server. Please check your hosting environment or services and ensure everything is functioning correctly.</p>
      </div>
      <div class="footer"> This is an automated message from your monitoring system. </div>
    </div>
  </body>
</html>
```
## Telegram Message

``` text
🚨 Your server is DOWN!
❌ URL: https://magiclogon.xyz
🕒 Time: {{ $('Schedule Trigger').item.json['Readable time'] }}
```

