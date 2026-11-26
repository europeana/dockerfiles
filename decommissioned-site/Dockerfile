FROM nginx:stable-alpine@sha256:caf4e1e032a20f9c3c5e28fc7f25ffd768ad8677b4975c54193075997b3a97e3

ENV NGINX_ENVSUBST_TEMPLATE_DIR=/usr/share/nginx/templates
ENV NGINX_ENVSUBST_OUTPUT_DIR=/usr/share/nginx/html
ENV DECOMMISSION_TITLE="Decommissioned website"
ENV DECOMMISSION_NOTICE="This site has been decommissioned."

COPY . /
