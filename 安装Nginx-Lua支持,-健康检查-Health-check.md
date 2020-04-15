参考: https://www.bbsmax.com/A/o75NQxWJW3/

## 安装Lua JIT
```
$ wget http://luajit.org/download/LuaJIT-2.x.x.tar.gz
  
$ tar -zxvf LuaJIT-2.x.x.tar.gz
  
$ cd LuaJIT-
  
$ make
  
$ make install
  
$ export LUAJIT_LIB=/usr/local/lib
  
$ export LUAJIT_INC=/usr/local/include/luajit-2.0
  
$ rm /usr/local/lib/libluajit-5.1.so*
 
# 导出环境变量LUAJIT_LIB和LUAJIT_INC是为了后续编译lua-nginx-module模块使用。删除libluajit的所有动态链接库是为了保证后续编译时是静态链接，否则默认为动态链接。
```

## 下载模块
* Nginx的Lua模块lua-nginx-module
* Nginx开发包ngx_devel_kit
* Nginx upstream Lua模块lua-upstream-nginx-module
*  pcre库
*  openssl库
*  Nginx源码


## 编译安装Nginx

```  
./configure --prefix=/opt/apps/nginxlua --user=nobody --group=nobody --with-http_ssl_module --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module   --with-http_gunzip_module --with-http_gzip_static_module --with-http_stub_status_module   --with-threads  --with-file-aio --with-http_v2_module --with-stream --with-stream_ssl_module   --add-module=../lua-nginx-module-0.10.11 --add-module=../lua-upstream-nginx-module-0.07 --with-openssl=../openssl-OpenSSL_1_0_2n --with-pcre=../pcre-8.38
```

实际路径按自己需要调整.

## 使用
查看upstream https://github.com/openresty/lua-upstream-nginx-module#readme
```
http {
    upstream foo.com {
        server 127.0.0.1 fail_timeout=53 weight=4 max_fails=100;
        server agentzh.org:81;
    }
 
    upstream bar {
        server 127.0.0.2;
    }
 
    server {
        listen 8080;
 
        # sample output for the following /upstream interface:
        # upstream foo.com:
        #     addr = 127.0.0.1:80, weight = 4, fail_timeout = 53, max_fails = 100
        #     addr = 106.184.1.99:81, weight = 1, fail_timeout = 10, max_fails = 1
        # upstream bar:
        #     addr = 127.0.0.2:80, weight = 1, fail_timeout = 10, max_fails = 1
 
        location = /upstreams {
            default_type text/plain;
            content_by_lua_block {
                local concat = table.concat
                local upstream = require "ngx.upstream"
                local get_servers = upstream.get_servers
                local get_upstreams = upstream.get_upstreams
 
                local us = get_upstreams()
                for _, u in ipairs(us) do
                    ngx.say("upstream ", u, ":")
                    local srvs, err = get_servers(u)
                    if not srvs then
                        ngx.say("failed to get servers in upstream ", u)
                    else
                        for _, srv in ipairs(srvs) do
                            local first = true
                            for k, v in pairs(srv) do
                                if first then
                                    first = false
                                    ngx.print("    ")
                                else
                                    ngx.print(", ")
                                end
                                if type(v) == "table" then
                                    ngx.print(k, " = {", concat(v, ", "), "}")
                                else
                                    ngx.print(k, " = ", v)
                                end
                            end
                            ngx.print("\n")
                        end
                    end
                end
            }
        }
    }
}
``` 

健康检测 & 查看健康状态  https://github.com/openresty/lua-resty-upstream-healthcheck
```
http {
    lua_package_path "/path/to/lua-resty-upstream-healthcheck/lib/?.lua;;";
 
    # sample upstream block:
    upstream foo.com {
        server 127.0.0.1:12354;
        server 127.0.0.1:12355;
        server 127.0.0.1:12356 backup;
    }
 
    # the size depends on the number of servers in upstream {}:
    lua_shared_dict healthcheck 1m;
 
    lua_socket_log_errors off;
 
    init_worker_by_lua_block {
        local hc = require "resty.upstream.healthcheck"
 
        local ok, err = hc.spawn_checker{
            shm = "healthcheck",  -- defined by "lua_shared_dict"
            upstream = "foo.com", -- defined by "upstream"
            type = "http",
 
            http_req = "GET /status HTTP/1.0\r\nHost: foo.com\r\n\r\n",
                    -- raw HTTP request for checking
 
            interval = 2000,  -- run the check cycle every 2 sec
            timeout = 1000,   -- 1 sec is the timeout for network operations
            fall = 3,  -- # of successive failures before turning a peer down
            rise = 2,  -- # of successive successes before turning a peer up
            valid_statuses = {200, 302},  -- a list valid HTTP status code
            concurrency = 10,  -- concurrency level for test requests
        }
        if not ok then
            ngx.log(ngx.ERR, "failed to spawn health checker: ", err)
            return
        end
 
        -- Just call hc.spawn_checker() for more times here if you have
        -- more upstream groups to monitor. One call for one upstream group.
        -- They can all share the same shm zone without conflicts but they
        -- need a bigger shm zone for obvious reasons.
    }
 
    server {
        ...
 
        # status page for all the peers:
        location = /status {
            access_log off;
            allow 127.0.0.1;
            deny all;
 
            default_type text/plain;
            content_by_lua_block {
                local hc = require "resty.upstream.healthcheck"
                ngx.say("Nginx Worker PID: ", ngx.worker.pid())
                ngx.print(hc.status_page())
            }
        }
    }
}
```

改进版的healthe check:  https://github.com/cnscud/lua-resty-upstream-healthcheck 