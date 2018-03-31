#### 自动运行 ss-manager

在 s 端运行`ssmgr`时，只需加上一个`-r`的参数，便可省去运行`ss-manager`的步骤，由`ssmgr`负责去运行，当然首先系统里需要以及安装了对应版本的 shadowsocks 才行。默认为运行 libev 版，加密方式 aes-256-cfb：

```
ssmgr -c xxx.yml -r
ssmgr -c xxx.yml -r libev
ssmgr -c xxx.yml -r libev:aes-256-gcm
ssmgr -c xxx.yml -r python:aes-256-gcm
```

#### 使用Docker快速部署 s 端

1. 安装 Docker
2. 创建配置文件，这里假设路径为`/your/config/file/default.yml`

    ```
    type: s
    shadowsocks:
      address: 127.0.0.1:1234
    manager:
      address: 0.0.0.0:5678
      password: 'mypassword'
    db: 'db.sqlite'
    ```

3. 运行

    ```
    docker run \
        --name ssmgr \
        -idt \
        --restart always \
        -v /your/config/file:/root/.ssmgr \
        --net=host \
        gyteng/ssmgr \
        ssmgr -r libev:aes-256-cfb -c default.yml
    ```

4. 现在即可在 Web 端添加节点了

#### 自定义服务器显示地址

有时候，s 端的实际地址跟想要显示给用户的地址不相同，假设原本是`1.1.1.1`，想给用户显示`2.2.2.2`，只需在 Web 端编辑服务器，把地址写成`1.1.1.1:2.2.2.2`，这样 m 端实际通信的地址是冒号前面的部分，展示给用户的是冒号后面的部分。

#### 使用端口偏移功能

在编辑服务器时，默认的“端口偏移”值为0，当这个值不为0的时候（可以是负数），会使该节点所有端口都加上这个偏移量。当需要一台机作为两个节点使用时，用这个就能错开端口号避免冲突。

#### 自定义首页图标

在配置文件里加上 icon 便可指定首页图片，可使用绝对路径或者只填文件名（默认在`~/.ssmgr`里找），建议图片大小为 256 x 256

```
webgui:
  use: true
  host: '0.0.0.0'
  port: '80'
  site: 'https://yourwebsite.com'
  icon: 'icon.png'
```

#### 转发 smtp 协议

对于一些不支持 smtp 协议的 VPS，可通过代理转发的方式转到一台支持的 VPS 上面去发邮件，加上一个`proxy`参数：

```
email:
  use: true
  type: 'smtp'
  username: 'username'
  password: 'password'
  host: 'smtp.your-email.com'
  proxy: 'socks://127.0.0.1:1234/'
```

#### 使用 CDN

以 firebase 为例，先创建 `firebase.json`：

```
{
  "database": {
    "rules": "database.rules.json"
  },
  "hosting": {
    "public": "cdn",
    "headers": [
      {
        "source": "**/*.*",
        "headers": [
          {
            "key": "Access-Control-Allow-Origin",
            "value": "*"
          }
        ]
      }
    ]
  }
}
```

然后将对应的静态文件放入cdn文件夹：

```
--- firebase.json
\-- cdn --- libs
        \-- public --- views
```

然后 deploy 到 firebase 上，最后在配置文件加上 cdn 的相应路径即可：

```
webgui:
  use: true
  host: '0.0.0.0'
  port: '80'
  site: 'https://yourwebsite.com'
  cdn: 'https://xxx.xxx.com'
```

#### 使用 JSON 格式的配置文件

如果不想使用 yaml 格式的配置文件，或者担心缩进出错，可采用 JSON 格式，首先配置文件要以`.json`结尾，s 端像这样：

```
{
  "type": "s",
  "shadowsocks": {
    "address": "127.0.0.1:4000"
  },
  "manager": {
    "address": "0.0.0.0:4001",
    "password": "123456"
  },
  "db": "ss.sqlite"
}
```

#### 自定义首页皮肤

在配置文件加 skin 字段即可自定义皮肤：

```
webgui:
  use: true
  skin: 'default'
```
皮肤的 html 文件位于路径`/plugins/webgui/public/views/skin`，可以自行添加。需要注意的是，以`fs_`开头的皮肤会占据首页的所有空间，需要自行加上“登录”“注册”按钮，而不以`fs_`开头则保留了顶部的导航栏。