FROM pretix/standalone:stable@sha256:675fbcd9949f7b7a03e1e16911b6bd4c5083dfcee4c047cc5a8bd4eb3961dd17

USER root

ENV IMAGE_CRON_DIR="/image/cron" \
    IMAGE_CONFIG_DIR="/image/config"

ADD files /image
COPY crontab /tmp/crontab

RUN mv /image/supervisord/crond.conf /etc/supervisord/crond.conf && \
    pip install crontab && chmod 644 $IMAGE_CONFIG_DIR/ssl/*.crt && chmod +x $IMAGE_CRON_DIR/cron.py

USER pretixuser

EXPOSE 443

ENTRYPOINT ["pretix"]
CMD ["all"]