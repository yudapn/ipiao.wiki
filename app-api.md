#APP接口

* [通讯协议](#通讯协议)
* [界面路由协议](#界面路由协议)
* [接口调试工具](#接口调试工具)
* [通用](#通用)
    * [1001 获取开通的城市列表](#1001 获取开通的城市列表)
    * 1002 获取省市区数据
    * 1101 首页 - 首页数据
    * 1201 首页 - 搜索热门关键词
    * 1202 首页 - 搜索提示关键词
    * 1203 首页 - 搜索结果列表
    * 1301 发现 - 发现列表
    * 1302 发现 - 发现详情
* 演出
    * 3001 演出列表
    * 3002 演出详情
    * 3003 演出票价
    * 3050 下订单
    * 3051 获取用户订单
    * 3052 获取订单详情
* 酒店
    * 4001 获取关键字
    * 4002 酒店列表
    * 4003 酒店详情
    * 4050 下订单
    * 4051 获取用户订单
    * 4052 获取订单详情

##通讯协议
app应用通过HTTP方式向服务器发起请求（支持POST和GET），发送请求时必须带有一个req参数，其值要求是JSON格式。  
服务器在接收到请求之后，会将处理结果以JSON格式返回。  
注意：  
1.JSON格式中的数值类型统一成字符串。  
2.若采用GET方式发起请求，必须对参数req的值进行UrlEncode。

* 请求地址
```
详见各接口
```
* 请求参数req的值
```
{"v":"1.0","o":"android","t":"1457018312","an":"ipiao","av":"1.0.0","ci":"","lu":"0","lt":"","args":{}}

v  表示协议的版本号(version)，目前是“1.0”，必须传递；  
o  表示客户端的操作系统(os)，例如：“ios”或“android”或“wap”，必须传递；  
t  表示客户端的当前北京时间(time)，时间戳格式，必须传递；  
an 表示app的名称(app_name)，与服务器约定，例如：“ipiao”，必须传递；  
av 表示app的版本号(app_version)，例如：“1.0.0”，必须传递；  
ci 表示当前城市ID(city_id)，若没有就传空字符串“”，必须传递；  
lu 表示登录的用户ID(login_user_id)，若没有登录就传“0”或空字符串“”，必须传递；  
lt 表示登录的标志token(login_token)，指原登录接口返回的auth，若没有登录就传空字符串“”，必须传递；  
args 是各接口定义的请求参数(arguments)，若不需要参数就传空对象“{}”，必须传递；
```
* 返回数据
```
{"code":"200","message":"成功","runtime":"0.120","result":{}}

200 成功  
400 协议有误  
500 参数有误  
501 用户未登录  
900 （其它未定义的错误）  
......（待扩展）
```

* 例如：获取开通的城市列表  
```
POST方式：
POST /api/app/city.php
req : {"v":"1.0","o":"android","t":"1457018312","an":"ipiao","av":"1.0.0","ci":"","lu":"0","lt":"","args":{"op":"home"}}
```

```
GET方式：
GET /api/app/city.php?req=%7B%22v%22%3A%221.0%22%2C%22o%22%3A%22android%22%2C%22t%22%3A%221457018312%22%2C%22an%22%3A%22ipiao%22%2C%22av%22%3A%221.0.0%22%2C%22ci%22%3A%22%22%2C%22lu%22%3A%220%22%2C%22lt%22%3A%22%22%2C%22args%22%3A%7B%22op%22%3A%22home%22%7D%7D
```

##界面路由协议

* APP形式
```
ipiao://goto?type=inner_app&pcode=movie_detail&aid=162396
ipiao://goto?type=inner_app&pcode=movie_seat&seq_no=TXPC1457175601000052401

inner_app 内部APP，APP本身的界面
outer_app 外部APP，用于调起其他APP的界面
```

* 网页形式
```
ipiao://goto?type=inner_web&showtitle=1&url=http%3A%2F%2Fm.ipiao.com%2Fmovie_detail.php%3Faid%3D162396%26cid%3D1901

inner_web 内部网页，例如：嵌在内部的WebView
outer_web 外部网页，例如：微信右上角的“在浏览器中打开”
showtitle 关于头部的显示参数，1显示头部、2不显示头部
```

* 各界面编码
    * 首页 ipiao://goto?type=inner_app&pcode=index
    * 电影列表页 ipiao://goto?type=inner_app&pcode=movie_list
    * 电影详情页 ipiao://goto?type=inner_app&pcode=movie_detail&aid=1
    * 演唱会列表页 ipiao://goto?type=inner_app&pcode=concert_list&category=show
    * 演唱会详情页 ipiao://goto?type=inner_app&pcode=concert_detail&aid=2
    * 门票列表页 ipiao://goto?type=inner_app&pcode=concert_list&category=menpiao
    * 门票详情页 ipiao://goto?type=inner_app&pcode=concert_detail&aid=3
    * 体育赛事列表页 ipiao://goto?type=inner_app&pcode=concert_list&category=sport
    * 体育赛事详情页 ipiao://goto?type=inner_app&pcode=concert_detail&aid=3
    * 酒店列表页 ipiao://goto?type=inner_app&pcode=hotel_list
    * 酒店详情页 ipiao://goto?type=inner_app&pcode=hotel_detail&aid=4

## 接口调试工具
/api/app/tool.php
可用浏览器打开，进行调试。

## 通用

###获取开通的城市列表

* 请求地址
```
/api/app/city.php
```

* 请求参数
```
{"op":"movie"}

操作类型
movie 电影
show 演出
hotel 酒店
```

* 返回数据
```
{
    "code": "200",
    "message": "成功",
    "runtime": "0.067",
    "result": {
        "hot_city": [
            {
                "id": "1901",
                "name": "广州",
                "character": "G"
            },
            {
                "id": "1903",
                "name": "深圳",
                "character": "S"
            }
        ],
        "city_character": {
            "A": [
                {
                    "id": "1208",
                    "name": "安庆",
                    "character": "A"
                }
            ],
            "B": [
                {
                    "id": "1516",
                    "name": "滨州",
                    "character": "B"
                },
                {
                    "id": "1",
                    "name": "北京",
                    "character": "B"
                }
            ]
        }
    }
}
```