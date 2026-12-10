# Carries the protofiles for other images to copy: `COPY --from=ghcr.io/wolfstar-project/grpc-protofiles`.
# The minor version is pinned, so the nightly build picks up Alpine's patches but not a new release.
FROM alpine:3.25

LABEL org.opencontainers.image.source="https://github.com/wolfstar-project/wardrobe"
LABEL org.opencontainers.image.description="WolfStar gRPC protofiles"

COPY ./*.proto /wolfstar/assets/protos/
