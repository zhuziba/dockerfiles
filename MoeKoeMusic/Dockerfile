FROM alpine:3.25.1 AS builder
ARG MOEKOE_COMMIT=51a00fd5b0c0d88db23e9303943f49bf03c680ba
ARG KUGOU_API_COMMIT=308548850f76ce750bf076e6fbf3256044c2e390
RUN apk add --no-cache git nodejs npm
WORKDIR /usr/src
RUN git clone https://github.com/MoeKoeMusic/MoeKoeMusic.git app
RUN git -C /usr/src/app checkout --detach "$MOEKOE_COMMIT"
RUN git clone https://github.com/MakcRe/KuGouMusicApi api
RUN git -C /usr/src/api checkout --detach "$KUGOU_API_COMMIT"
RUN npm install --global pnpm@12.29.0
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
