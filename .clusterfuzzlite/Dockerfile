# Build image for ClusterFuzzLite. Pinned by digest; Dependabot keeps it current (docker ecosystem).
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:354cda6dc7148d929573b70399280ca2ae7768ddd1cf9b6bca4872e5e361ec2d
COPY . $SRC/whittle
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/whittle
