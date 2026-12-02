FROM registry.redhat.io/ubi9/go-toolset@sha256:03becdb9dd4e40dc65cd68fdf2c97e3a9ea513ef68990de6438ce67909c62d5d AS builder

ENV GOEXPERIMENT=strictfipsruntime

COPY build .

RUN CGO_ENABLED=1 GO111MODULE=on go build -a -mod=vendor -ldflags="-s -w" -tags="strictfipsruntime" -o bundle ./cmd/bundle

FROM registry.redhat.io/ubi9/ubi-minimal-pqc@sha256:96833aa91862c13fe3a2df8c09c6321d5e71619bff1179ee1d71251174188c4a

ENV PATH="$PATH:/ko-app"

COPY --from=builder /opt/app-root/src/bundle /ko-app/bundle
COPY LICENSE /licenses/

USER 1000

ENTRYPOINT ["/ko-app/bundle"]

LABEL \
    com.redhat.component="shipwright-build-bundle" \
    cpe="cpe:/a:redhat:openshift_pipelines:1.25::el9" \
    description="Red Hat OpenShift Pipelines Shipwright Build Bundle" \
    distribution-scope="public" \
    io.k8s.description="Red Hat OpenShift Pipelines Shipwright Build Bundle" \
    io.k8s.display-name="Red Hat OpenShift Pipelines Shipwright Build Bundle" \
    io.openshift.tags="builds,image-bundler" \
    maintainer="openshift-pipelines@redhat.com" \
    name="openshift-pipelines/shipwright-build-bundle-rhel9" \
    release="1" \
    summary="Red Hat OpenShift Pipelines Shipwright Build Bundle" \
    url="https://github.com/redhat-openshift-builds/shipwright-io" \
    vendor="Red Hat, Inc." \
    version="v1.25.0"
