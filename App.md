App là 1 ứng dụng của hệ thống VhmisSystem

# Cấu trúc (in-development)

    AppName/
    -- Config/
    -- Controller/
    -- Model/
    -- View/
      -- Template1/
        -- Controller/
          -- Action.php
        -- client/
          -- css/
          -- js/
          -- Gruntfile.js
        -- Config.php

# Đưa App vào hệ thống (in-development)

## Cấu trúc hệ thống

    VhmisSystem
    -- Apps
      -- App1
      -- App2

## Client

Client là các file javascript, css (sass), font, image ... riêng của app. Trong thư mục client, cần có file Gruntfile.js để build client cho hệ thống. Grunt ít nhất phải có 3 lệnh ``dev``, ``default`` (tương tự với ``dev``) và ``pro``.

- ``dev``, ``default``: lệnh build dành cho phát triển.
- ``pro``: lệnh build dành cho sử dụng (bản min thu gọn).

Kết quả của mỗi lệnh build trên đều xuất ra 1 thư mục có cấu trúc sau

    ..../dist
        -- css
        -- js
        -- font
        -- img

Cấu trúc đơn giản nhất của 1 app là

    css/main.scss
    js/main.js

Khi build sẽ cho ra

    css/main.css
    js/main.js

Các lệnh của hệ thống để build client cho từng app và toàn bộ app là: ``vhmissystem buill-client appname``, ``vhmissystem buill-client``