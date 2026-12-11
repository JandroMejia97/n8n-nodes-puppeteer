FROM n8nio/n8n:latest

USER root

# n8n 2.x removed apk from its image; restore it from Alpine
COPY --from=alpine:3.23 /sbin/apk /sbin/apk
COPY --from=alpine:3.23 /usr/lib/libapk.so.3.0.0 /usr/lib/libapk.so.3.0.0
COPY --from=alpine:3.23 /etc/apk /etc/apk
COPY --from=alpine:3.23 /lib/apk /lib/apk
COPY --from=alpine:3.23 /usr/share/apk /usr/share/apk

# Install Chrome dependencies and Chrome
RUN apk add --no-cache \
    chromium \
    nss \
    glib \
    freetype \
    freetype-dev \
    harfbuzz \
    ca-certificates \
    ttf-freefont \
    udev \
    ttf-liberation \
    font-noto-emoji \
		font-terminus \
		font-inconsolata \
		font-dejavu \
		font-noto \
		font-noto-cjk \
		font-awesome \
		font-noto-extra \
		font-isas-misc

# Tell Puppeteer to use installed Chrome instead of downloading it
ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true PUPPETEER_SKIP_DOWNLOAD=true \
    PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser

# Install n8n-nodes-puppeteer in a permanent location
RUN mkdir -p /opt/n8n-custom-nodes && \
    cd /opt/n8n-custom-nodes && \
    npm install n8n-nodes-puppeteer --legacy-peer-deps && \
    chown -R node:node /opt/n8n-custom-nodes

# Copy our custom entrypoint
COPY docker-custom-entrypoint.sh /docker-custom-entrypoint.sh
RUN chmod +x /docker-custom-entrypoint.sh && \
    chown node:node /docker-custom-entrypoint.sh

USER node

ENTRYPOINT ["/docker-custom-entrypoint.sh"]
