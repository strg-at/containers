FROM mysql:26.10.0@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92

LABEL name=@strg-at/mysql-db-init
LABEL maintainer=STRG.

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
