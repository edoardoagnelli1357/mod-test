FROM owasp/modsecurity-crs:nginx

# Add our custom nginx site config into the image so the entrypoint can write generated files
# The build context is the repository root, so copy from the repo path.
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf
RUN chmod 644 /etc/nginx/conf.d/default.conf || true
