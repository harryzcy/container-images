FROM library/golang:1.27.5-alpine3.24@sha256:73ccbb50bd7aee45389a12248d61e76f144a841429551fd6208201b535b09868 AS builder

# renovate: datasource=go depName=kustomize packageName=sigs.k8s.io/kustomize/kustomize/v5 versioning=semver
ENV VERSION="v5.8.3"

ENV CGO_ENABLED=0
ENV GOTOOLCHAIN=local

RUN go install -trimpath -ldflags="-w -s" "sigs.k8s.io/kustomize/kustomize/v5@${VERSION}" \
  && echo "$VERSION" > /VERSION

FROM library/alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

#checkov:skip=CKV_DOCKER_2: no HEALTHCHECK

# git and ssh are needed to fetch remote bases and components.
RUN apk add --no-cache ca-certificates git openssh-client \
  && addgroup -g 65532 nonroot && adduser -u 65532 -G nonroot -S nonroot

COPY --from=builder --chown=nonroot:nonroot /go/bin/kustomize /bin/kustomize
COPY --from=builder --chown=nonroot:nonroot /VERSION /VERSION

WORKDIR /workspace

USER nonroot:nonroot
ENTRYPOINT ["/bin/kustomize"]
