FROM library/golang:1.27.5-alpine3.24@sha256:73ccbb50bd7aee45389a12248d61e76f144a841429551fd6208201b535b09868 AS builder

# renovate: datasource=go depName=kustomize packageName=sigs.k8s.io/kustomize/kustomize/v5 versioning=semver
ENV VERSION="v5.8.3"

ENV CGO_ENABLED=0
ENV GOTOOLCHAIN=local

RUN go install -trimpath -ldflags="-w -s" "sigs.k8s.io/kustomize/kustomize/v5@${VERSION}" \
  && echo "$VERSION" > /VERSION

FROM library/alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

#checkov:skip=CKV_DOCKER_2: no HEALTHCHECK

# git and ssh are needed to fetch remote bases and components.
RUN apk add --no-cache ca-certificates git openssh-client \
  && addgroup -g 65532 nonroot && adduser -u 65532 -G nonroot -S nonroot

COPY --from=builder --chown=nonroot:nonroot /go/bin/kustomize /bin/kustomize
COPY --from=builder --chown=nonroot:nonroot /VERSION /VERSION

WORKDIR /workspace

USER nonroot:nonroot
ENTRYPOINT ["/bin/kustomize"]
