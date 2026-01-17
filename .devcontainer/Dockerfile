FROM node:24-alpine

# Git、ブラウザ、X11/Wayland関連パッケージをインストール
RUN apk add --no-cache \
    git \
    bash \
    chromium \
    chromium-chromedriver \
    xauth \
    ttf-freefont \
    ttf-dejavu \
    ttf-liberation \
    && rm -rf /var/cache/apk/*

# Cloudflare CLI (wrangler) をグローバルにインストール
RUN npm install -g wrangler

# Chromiumをrootで実行できるようにする（セキュリティ警告を回避）
ENV CHROME_BIN=/usr/bin/chromium-browser
ENV CHROMIUM_FLAGS="--no-sandbox --disable-dev-shm-usage"

# nodeユーザーで作業
USER node

WORKDIR /workspace
