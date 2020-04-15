##使用系统的VPN拨号

每次拨号后可以自己设置路由: route  add -net 192.168.6 -interface ppp0  (一般都是 ppp0, 不确定请使用netstat -nr 查看)

(一次性) 使用脚本设置路由: 编写脚本 /etc/ppp/ip-up文件, 属性 755, 内容:

```
#!/bin/bash
 
case "$5" in
    192.168.80.101)
                /sbin/route add -net 192.168.8 -interface $1
                /sbin/route add -net 192.168.92 -interface $1
                ;;
    192.168.80.11)
        /sbin/route add -net 192.168.8 -interface $1
        ;;
    *)
        ;;
esac
exit 0
```

具体可以根据实际情况调整, 例如还可以增加 192.168.88

 

## 参考文章  
* http://www.nickebo.net/adding-a-custom-route-to-a-vpn-in-mac-os-x/
* http://www.constrainedrandom.com/2011/mac-os-vpn-routing/