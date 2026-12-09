FROM fedora:43@sha256:49b5f0ab05516b1a8168c79f295da65e8d8db1cae275a4bec007c0b88cd19ffb

COPY fleet-osquery_amd64.rpm /
COPY run-fleetd.sh /
RUN chmod +x /run-fleetd.sh

RUN dnf install --assumeyes ca-certificates && dnf clean all

RUN dnf install --assumeyes /fleet-osquery_amd64.rpm && dnf clean all

ENTRYPOINT ["/run-fleetd.sh"]
