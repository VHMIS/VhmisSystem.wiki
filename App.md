App là 1 ứng dụng của hệ thống VhmisSystem

# Cấu trúc 

    AppName
    -- Config
    -- Controller
    -- Model
    -- View
      -- Template1
        -- Controller
          -- Action.php
        -- client
          -- css
          -- js
        -- Config.php

# Đưa App vào hệ thống

## Cấu trúc hệ thống

    VhmisSystem
    -- Apps
      -- App1
      -- App2

## Build (in-development)

Để build client, copy các file trong thư mục ``[AppName:1]/Template/[TemplateName:2]/client`` vào thư mục ``client/[2]/[1]/``

Lệnh giúp đỡ ``vhmissystem buill-client appname``
