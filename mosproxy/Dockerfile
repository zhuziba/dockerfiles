FROM golang:1.27.5-alpine3.25 AS builder
ARG MOSPROXY_COMMIT=80afb0117d50963642e49404525589820743620a
RUN set -ex \
        && apk --no-cache add wget curl git make \
        && git clone https://github.com/IrineSistiana/mosproxy.git /usr/src/mosproxy \
        && git -C /usr/src/mosproxy checkout --detach "$MOSPROXY_COMMIT" \
        && cd /usr/src/mosproxy && go build -o /usr/src/mosproxy/mosproxy \
        && wget -O /tmp/gfw.conf https://raw.githubusercontent.com/zhuziba/mosdnsrules/d72099c9884909f6e020871d641fddb8fc832ca3/cdns/gfw.conf \
        && wget -O /tmp/accelerated-domains.china.conf https://raw.githubusercontent.com/zhuziba/mosdnsrules/d72099c9884909f6e020871d641fddb8fc832ca3/cdns/accelerated-domains.china.conf
##### Runtime
FROM alpine:3.25.1 AS runtime
ENV MOSPROXY_JSONLOGGER=true
COPY --from=builder /usr/src/mosproxy/mosproxy /usr/bin/mosproxy
COPY --from=builder /tmp/gfw.conf  /rules/gfw.conf 
COPY --from=builder /tmp/accelerated-domains.china.conf /rules/accelerated-domains.china.conf
ADD entrypoint.sh /entrypoint.sh
RUN set -ex \
        && apk update -f && apk upgrade \
        && apk --no-cache add -f ca-certificates bash tzdata \
        && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
        && echo "Asia/Shanghai" > /etc/timezone \
        && chmod +x /entrypoint.sh \
        && rm -rf /var/cache/apk/*
VOLUME /mosproxy
EXPOSE 53 8090
ENTRYPOINT ["/entrypoint.sh"]
