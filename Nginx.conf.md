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
    resolver 127.0.0.1 8.8.8.8 1.1.1.1 valid=300s;
    resolver_timeout 5s;
    

    lua_package_path "/opt/homebrew/share/lua/5.4/?.lua;;";
    lua_package_cpath "/opt/homebrew/lib/lua/5.4/?.so;;";

    include /usr/local/openresty/nginx/conf.d/fluxgate_upstreams.conf;
    lua_shared_dict fluxgate_shared_dict 1m;

    init_worker_by_lua_block {
        local fluxgate_shared_dict = ngx.shared.fluxgate_shared_dict

        local index_config_initialized = fluxgate_shared_dict:get("index_config_initialized")

        if not index_config_initialized then
            local file_path = "/usr/local/openresty/lualib/flux_gate/console/index.html"
            local base_url = "http://localhost:9090"

            -- Read the index.html file
            local file = io.open(file_path, "r")
            if not file then
                ngx.status = ngx.HTTP_INTERNAL_SERVER_ERROR
                ngx.say("Could not read index.html")
                return
            end

            local content = file:read("*all")
            file:close()

            -- Replace the placeholder with the base URL
            content = string.gsub(content, "{{API_BASE_URL}}", base_url)

            local file = io.open(file_path, "w")
            if not file then
                ngx.status = ngx.HTTP_INTERNAL_SERVER_ERROR
                ngx.say("Could not read index.html")
                return
            end
            
            file:write(content)
            file:close()
            
            -- Cache the replaced content for subsequent requests
            fluxgate_shared_dict:set("index_config_initialized", true)
            fluxgate_shared_dict:set("cached_index", content)

            ngx.header.content_type = "text/html"
            ngx.say(content)
        else
            -- Serve the cached content
            local cached_content = fluxgate_shared_dict:get("cached_index")
            if cached_content then
                ngx.header.content_type = "text/html"
                ngx.say(cached_content)
            else
                ngx.status = ngx.HTTP_INTERNAL_SERVER_ERROR
                ngx.say("Cached content not found")
            end    
        end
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
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

    
        location / {
            root   html;
            index  index.html index.htm;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }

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

        location /upstream {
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
            content_by_lua_file /usr/local/openresty/lualib/flux_gate/core/utils/upstream_nginx_utils.lua;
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
                local json = require("cjson")
                local gate = require("flux_gate/core/gate")
                local restClientUtils = require("flux_gate/core/utils/restapi_client_utils")
                local gateData = gate.resolve(ngx)

                local logger = require "flux_gate/core/utils/logger"
                logger.debug("(nginx.conf) gateData: ".. json.encode(gateData))

                logger.debug("(nginx.conf) gate: ".. tostring(gateData.gate))
                logger.debug("(nginx.conf) old_url_upstream: ".. tostring(gateData.metadata.old_url_upstream))
                logger.debug("(nginx.conf) new_url_upstream: ".. tostring(gateData.metadata.new_url_upstream))
                local gatedUrl = gateData.gatedUrl
                if (not gateData.gate and gateData.metadata.old_url_upstream) or (gateData.gate and gateData.metadata.new_url_upstream) then
                    logger.debug("(nginx.conf) going to upstream: ".. gatedUrl)
                    ngx.var.target_url = gatedUrl
                else 
                    logger.debug("(nginx.conf) calling url using restClientUtils: ".. gatedUrl)
                    restClientUtils.invoke(gatedUrl)
                end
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