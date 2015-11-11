###适用范围
蚂蜂窝公司内部App接入支付宝和微信支付

###业务流程
![APPSDK调用流程](https://github.com/nuaazdh/payment/blob/master/wiki/paysdk_flow.png)

###调用接口
| 参数名称        |  类型           | 是否必须  | 说明 |
| :------------- |:-------------| :-----| :----- |
|channel     | string |  Y | 支付渠道，目前只支持'alipay'和'weixin' |
| app_name     | string      |  Y | 应用名称，用于区分业务和账号，命名方式：*业务名称*_*应用名称* ，全部为小写字母|
| order_id | string   |  Y | 业务订单ID号 |
| order_desc | string  |  Y  |  业务订单标题 |
| total_fee | string |  Y |  支付金额，以元计，精确到小数点后两位 |
| sign | string      |  Y | 签名，用于验证请求的合法性，详见`签名方法` |
| option | array      |  Y | 扩展字段，用于传递不同支付渠道的必须参数，详见`可选参数` |

* 签名方法

将app_name, order_id, total_fee 和 分配的key拼接为一个字符串，计算MD5值，转为大写，即得到请求的签名
... 示例
```php
$app_name = "sales_mall";
$order_id = "2015111100123";
$total_fee = "0.01";
$key = "UnWwjsy81Iuby5qTPnJadqxHAeJaxlfyQrZXmbPtx8Q="; 
$sign = strtoupper(md5($app_name.$order_id.$total_fee.$sign));
```
上述计算得到签名值：0BADBAAE0EC469FA9AA67EE132DB764B

* 可选参数

针对不同的支付渠道，各自有不同的必须参数

*支付宝*

目前支付宝的option可以为空

*微信*

微信支付option必须提供键值为`ip`的值。