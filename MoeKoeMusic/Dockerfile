FROM alpine:3.25.1 AS builder
ARG MOEKOE_COMMIT=ff57a4b99f81642ec02c1e97ce3b3d4fe7c5f25e
ARG KUGOU_API_COMMIT=ea838d367cd13650920448e4777c52fabbbc72f3
RUN apk add --no-cache git nodejs npm
WORKDIR /usr/src
RUN git clone https://github.com/MoeKoeMusic/MoeKoeMusic.git app
RUN git -C /usr/src/app checkout --detach "$MOEKOE_COMMIT"
RUN git clone https://github.com/MakcRe/KuGouMusicApi api
RUN git -C /usr/src/api checkout --detach "$KUGOU_API_COMMIT"
RUN npm install --global pnpm@12.31.0
RUN cd /usr/src/app && pnpm install --frozen-lockfile && pnpm run build:docker
RUN cd /usr/src/api && pnpm install --frozen-lockfile

FROM alpine:3.25.1 AS runtime
ENV PORT=6521
RUN apk add --no-cache tzdata nginx ca-certificates nodejs
COPY --from=builder /usr/src/api /app/api/
COPY --from=builder /usr/src/app/dist/ /app/dist/
COPY nginx.conf /etc/nginx/nginx.conf
COPY entrypoint.sh /entrypoint.sh
RUN ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
 && echo "Asia/Shanghai" > /etc/timezone \
 && chmod +x /entrypoint.sh \
 && rm -rf /var/cache/apk/* /tmp/*
VOLUME /app
EXPOSE 8080 6521
ENTRYPOINT ["/entrypoint.sh"]
