FROM registry.redhat.io/ubi9/go-toolset@sha256:03becdb9dd4e40dc65cd68fdf2c97e3a9ea513ef68990de6438ce67909c62d5d AS builder

ENV GOEXPERIMENT=strictfipsruntime

COPY build .

RUN CGO_ENABLED=1 GO111MODULE=on go build -a -mod=vendor -ldflags="-s -w" -tags="strictfipsruntime" -o image-processing ./cmd/image-processing

FROM registry.redhat.io/ubi9/ubi-minimal-pqc@sha256:96833aa91862c13fe3a2df8c09c6321d5e71619bff1179ee1d71251174188c4a

RUN \
  microdnf clean all && \
  rm -rf /var/cache/yum && \
  # The following setup is necessary so that this image can run as any user
  mkdir -p /shared-home/.docker /shared-home/.ssh && chmod -R 0777 /shared-home && \
  # This is the default user that will be used when strategy steps use different runAs configuration.
  # This must be in synchronization with our default configuration.
  echo 'nonroot:x:1000:1000:nonroot:/:/sbin/nologin' > /etc/passwd && \
  echo 'nonroot:x:1000:' > /etc/group

ENV PATH="$PATH:/ko-app"
ENV HOME="/shared-home"

COPY --from=builder /opt/app-root/src/image-processing /ko-app/image-processing
COPY LICENSE /licenses/

USER 1000

ENTRYPOINT ["/ko-app/image-processing"]

LABEL \
    com.redhat.component="shipwright-build-image-processing" \
    cpe="cpe:/a:redhat:openshift_pipelines:1.25::el9" \
    description="Red Hat OpenShift Pipelines Shipwright Build Image Processing" \
    distribution-scope="public" \
    io.k8s.description="Red Hat OpenShift Pipelines Shipwright Build Image Processing" \
    io.k8s.display-name="Red Hat OpenShift Pipelines Shipwright Build Image Processing" \
    io.openshift.tags="builds,image-processing" \
    maintainer="openshift-pipelines@redhat.com" \
    name="openshift-pipelines/shipwright-build-image-processing-rhel9" \
    release="1" \
    summary="Red Hat OpenShift Pipelines Shipwright Build Image Processing" \
    url="https://github.com/redhat-openshift-builds/shipwright-io" \
    vendor="Red Hat, Inc." \
    version="v1.25.0"
