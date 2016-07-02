List of `gypkg`-ready GYP projects:

| Project name     | Repo                                 | Sample gypkg deps string | Notes |
|-----------------:|-------------------------------------:|-------------------------:|------:|
| libuv            | https://github.com/libuv/libuv | `git://github.com/libuv/libuv.git@^1.9.0 => uv.gyp:libuv` | Requires `-Duv_library=static_library` command-line switch |
| OpenSSL          | https://github.com/gypkg/openssl     | `git://github.com/gypkg/openssl@~1.2.7 => openssl.gyp:openssl`| Versioning is tricky, see https://github.com/gypkg/openssl#versioning|
| ringbuffer       | https://github.com/gypkg/ringbuffer  | `git://github.com/gypkg/ringbuffer@^1.0.0 => ringbuffer.gyp:ringbuffer`||
| uv_link_t        | https://github.com/indutny/uv_link_t | `git://github.com/indutny/uv_link_t@^1.0.0 => uv_link_t.gyp:uv_link_t`||
| uv_http_t        | https://github.com/indutny/uv_http_t | `git://github.com/indutny/uv_http_t@^1.0.0 => uv_http_t.gyp:uv_http_t`||
| uv_ssl_t         | https://github.com/indutny/uv_ssl_t  | `git://github.com/indutny/uv_ssl_t@^1.0.0 => uv_ssl_t.gyp:uv_ssl_t`||