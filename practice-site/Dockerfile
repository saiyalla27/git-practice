FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
COPY css/ /usr/share/nginx/html/css/
COPY js/ /usr/share/nginx/html/js/
COPY nginx/default.conf /etc/nginx/conf.d/default.conf
EXPOSE 443
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl --fail --silent --show-error --max-time 3 \
    --cacert /tmp/voltpath-rootCA.crt https://localhost/ >/dev/null || exit 1