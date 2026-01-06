FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    build-essential \
    libpcre3-dev \
    libssl-dev \
    perl \
    make \
    wget \
    zlib1g-dev \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /tmp
RUN wget https://openresty.org/download/openresty-1.21.4.1.tar.gz \
    && tar -xzf openresty-1.21.4.1.tar.gz \
    && cd openresty-1.21.4.1 \
    && ./configure --prefix=/opt/openresty \
       --with-pcre-jit \
       --with-ipv6 \
       --without-http_redis2_module \
       --with-http_iconv_module \
       --with-http_postgres_module \
       --with-http_stub_status_module \
       -j8 \
    && make -j8 \
    && make install

COPY nginx.conf /opt/openresty/nginx/conf/nginx.conf

EXPOSE 80
CMD ["/opt/openresty/nginx/sbin/nginx", "-g", "daemon off;"]
