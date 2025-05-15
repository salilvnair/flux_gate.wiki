```nginx



#user  nobody;
worker_processes  5;

#error_log  logs/error.log;
error_log  logs/flux_gate.log  debug;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;
    include /usr/local/openresty/lualib/flux_gate/nginx/conf/fluxgate_resolver.conf;
    resolver_timeout 5s;
    include /usr/local/openresty/lualib/flux_gate/nginx/conf/fluxgate_upstreams.conf;
    

    lua_package_path "/opt/homebrew/share/lua/5.4/?.lua;;";
    lua_package_cpath "/opt/homebrew/lib/lua/5.4/?.so;;";

    lua_shared_dict fluxgate_shared_dict 1m;

    init_by_lua_block {
        local consoleUtils = require("flux_gate/core/utils/console_utils")
        local base_url = "http://localhost:9090"
        consoleUtils.initEnvConfigAndLoadHtml(base_url)
    }

    init_worker_by_lua_block {
        local configUtils = require("flux_gate/core/utils/config_utils")
        configUtils.initLatestConfigFromDb()
    }


    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       80;
        server_name localhost;
        return 301 https://$host$request_uri;
    }

    # server {
    #     listen 443 ssl;
    #     server_name localhost;

    #     ssl_certificate     /usr/local/openresty/ssl/cert.pem;
    #     ssl_certificate_key /usr/local/openresty/ssl/cert.key;
           
    #     ssl_session_cache    shared:SSL:1m;
    #     ssl_session_timeout  5m;

    #     ssl_protocols       TLSv1.2 TLSv1.3;
    #     ssl_ciphers         HIGH:!aNULL:!MD5;
    #     ssl_prefer_server_ciphers  on;
    #     add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    #     location /config {
    #         # Add CORS headers
    #         add_header Access-Control-Allow-Origin *;
    #         add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #         add_header Access-Control-Allow-Headers "Content-Type, Authorization";

    #         # Handle preflight requests
    #         if ($request_method = 'OPTIONS') {
    #             add_header Access-Control-Allow-Origin *;
    #             add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #             add_header Access-Control-Allow-Headers "Content-Type, Authorization";
    #             add_header Content-Length 0;
    #             add_header Content-Type text/plain;
    #             return 204;
    #         }
    #         content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/config_provider.lua;
    #     }

    #     location /configFile {
    #         # Add CORS headers
    #         add_header Access-Control-Allow-Origin *;
    #         add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #         add_header Access-Control-Allow-Headers "Content-Type, Authorization";

    #         # Handle preflight requests
    #         if ($request_method = 'OPTIONS') {
    #             add_header Access-Control-Allow-Origin *;
    #             add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #             add_header Access-Control-Allow-Headers "Content-Type, Authorization";
    #             add_header Content-Length 0;
    #             add_header Content-Type text/plain;
    #             return 204;
    #         }
    #         content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/config_file_provider.lua;
    #     }

    #     location /configModule {
    #         # Add CORS headers
    #         add_header Access-Control-Allow-Origin *;
    #         add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #         add_header Access-Control-Allow-Headers "Content-Type, Authorization";

    #         # Handle preflight requests
    #         if ($request_method = 'OPTIONS') {
    #             add_header Access-Control-Allow-Origin *;
    #             add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #             add_header Access-Control-Allow-Headers "Content-Type, Authorization";
    #             add_header Content-Length 0;
    #             add_header Content-Type text/plain;
    #             return 204;
    #         }
    #         content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/config_module_provider.lua;
    #     }

    #     location /availableResolvers {
    #         # Add CORS headers
    #         add_header Access-Control-Allow-Origin *;
    #         add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #         add_header Access-Control-Allow-Headers "Content-Type, Authorization";

    #         # Handle preflight requests
    #         if ($request_method = 'OPTIONS') {
    #             add_header Access-Control-Allow-Origin *;
    #             add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
    #             add_header Access-Control-Allow-Headers "Content-Type, Authorization";
    #             add_header Content-Length 0;
    #             add_header Content-Type text/plain;
    #             return 204;
    #         }
    #         content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/available_resolver_provider.lua;
    #     }
    # }

    #Console config
    server {
        listen 9090;
        server_name localhost;

        

        location /config {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/config_provider.lua;
        }

        location ~ ^/auth/(authorize|redirect)$ {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/auth/provider/auth_provider.lua;
        }

        location /saveConfigFile {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/config_file_provider.lua;
        }

        location ~ ^/nginx/(updateUpstream|updateNameResolver)$ {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/nginx_file_provider.lua;
        }

        location /configModule {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/config_module_provider.lua;
        }

        location /availableResolvers {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/available_resolver_provider.lua;
        }

        location /operators {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/operator_provider.lua;
        }

        location / {
            root /usr/local/openresty/lualib/flux_gate/console;
            index index.html;
        }
    }


    # Dummy server to test
    # server {
    #     listen 8888;
    #     server_name localhost;

    #     location ~ ^/(.+)$ {
    #         content_by_lua_block { 
    #             local json = require("cjson")
    #             local method = ngx.req.get_method()
    #             if method == "GET" then
    #                 ngx.header.content_type = "application/json; charset=utf-8"
    #                 ngx.status = ngx.HTTP_OK

    #                 local gate = require("flux_gate/core/gate")
    #                 local newUrl = gate.resolveUrl(ngx)
    #                 local json_string = json.encode({ resolvedUrl = newUrl })
    #                 json_string = string.gsub(json_string, "\\/", "/")
    #                 ngx.say(json_string)
    #             else
    #                 ngx.status = ngx.HTTP_NOT_ALLOWED
    #                 ngx.say(json.encode({ error = "Method not allowed" }))
    #             end
    #         }
    #     }
    # }

    server {
        listen 8888;
        server_name localhost;

        location /testLuaMySQL {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/test_db_provider.lua;
        }

        location /fluxgateConfigMySQL {
            # Add CORS headers
            add_header Access-Control-Allow-Origin *;
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Authorization";

            # Handle preflight requests
            if ($request_method = 'OPTIONS') {
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
                add_header Access-Control-Allow-Headers "Content-Type, Authorization";
                add_header Content-Length 0;
                add_header Content-Type text/plain;
                return 204;
            }
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/api/fluxgate_config_db_provider.lua;
        }
    }

    # upstream backend {
    #     server localhost:8888;
    # }

    # Flux Gate config
    server {
        listen 8881;
        listen 8882;
        listen 8883;
        server_name localhost;

        location ~ ^/(.+)$ {
            set $target_url "";
            access_by_lua_block {
                
            }

            proxy_pass http://$target_url;
            proxy_pass_header Connection;


            # proxy_set_header X-Real-IP $remote_addr;
            # proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            # proxy_set_header X-Forwarded-Proto $scheme;
            # proxy_set_header X-Original-URI $request_uri;
            # proxy_set_header User-Agent $http_user_agent;
            # proxy_set_header Accept $http_accept;
            # proxy_set_header Accept-Encoding $http_accept_encoding;
            # proxy_set_header Accept-Language $http_accept_language;
            # proxy_set_header Referer $http_referer;
            # proxy_set_header Authorization $http_authorization;

            # # Optional headers
            # proxy_set_header X-Forwarded-Host $host;
            # proxy_set_header X-Forwarded-Port $server_port;
            # proxy_set_header Cookie $http_cookie;
        }
    }

    server {
        listen 9991;
        listen 9992;
        listen 9993;
        server_name localhost;

        location ~ ^/(.+)$ {
            content_by_lua_block {
                local soapEndPointsService = require("flux_gate/core/service/soap_endpoints_service")
                soapEndPointsService.register()
            }
        }
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}




```