# Tor Hidden Service Dockerfile
# Custom build to ensure correct permissions for hidden_service directory

FROM alpine:3.19

RUN apk add --no-cache tor

# Create hidden_service directory with correct permissions
RUN mkdir -p /var/lib/tor/hidden_service && \
    chown -R tor:tor /var/lib/tor && \
    chmod 700 /var/lib/tor/hidden_service

USER tor

ENTRYPOINT ["tor", "-f", "/etc/tor/torrc"]
