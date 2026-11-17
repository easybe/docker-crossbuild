# check=skip=FromPlatformFlagConstDisallowed

# sarge cannot talk to current HTTPS servers, so fetch the sources here.
FROM --platform=$BUILDPLATFORM debian:trixie AS sources

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        git \
        && \
    rm -rf /var/lib/apt/lists/*

ARG GCC_REPO=https://github.com/easybe/gcc-aux.git
ARG GCC_BRANCH=aux
ARG BINUTILS_REPO=https://github.com/easybe/binutils-aux.git
ARG BINUTILS_BRANCH=aux

RUN mkdir /src && \
    git clone --depth 1 --branch "$GCC_BRANCH" "$GCC_REPO" /src/gcc && \
    rm -rf /src/gcc/.git && \
    git clone --depth 1 --branch "$BINUTILS_BRANCH" "$BINUTILS_REPO" \
        /src/binutils && \
    rm -rf /src/binutils/.git

# A separate stage, so a change to libfuture does not rebuild the toolchain.
FROM sources AS future

ARG FUTURE_REPO=https://github.com/easybe/aux-future.git
ARG FUTURE_BRANCH=main

RUN git clone --depth 1 --branch "$FUTURE_BRANCH" "$FUTURE_REPO" \
        /future && \
    rm -rf /future/.git

FROM --platform=linux/386 debian/eol:sarge

RUN apt-get update && \
    apt-get install -y \
        bison \
        bison-1.35 \
        bzip2 \
        file \
        flex \
        g++ \
        gcc \
        gcc-2.95 \
        gettext \
        m4 \
        make \
        patch \
        texinfo \
        && \
    rm -rf /var/lib/apt/lists/*

# sysroot holds usr/include, lib and usr/lib of an A/UX installation. The cross compiler keeps its own copy of what it needs.
#
# The 32-bit find of sarge fails on the inode numbers of the image's
# overlay file system, which leaves the A/UX headers unfixed. So build in a
# tmpfs and install to one at the final path, whose contents are copied
# into the image afterwards. The sources are mounted writable, since the
# build generates files in the GCC tree, but none of that ends up in the
# image.
RUN --mount=type=bind,source=sysroot,target=/usr/src/aux-sysroot \
    --mount=type=bind,from=sources,source=/src,target=/usr/src/aux,rw \
    --mount=type=tmpfs,target=/tmp/aux-build \
    --mount=type=tmpfs,target=/opt/aux \
    /usr/src/aux/gcc/contrib/aux/build-cross.sh /usr/src/aux-sysroot \
        /usr/src/aux/binutils /opt/aux /tmp/aux-build && \
    cp -a /opt/aux /opt/aux.out

RUN rm -rf /opt/aux && \
    mv /opt/aux.out /opt/aux

ENV PATH=/opt/aux/bin:$PATH

# libfuture adds libc functions and headers that A/UX lacks.
RUN --mount=type=bind,from=future,source=/future,target=/usr/src/future,rw \
    make -C /usr/src/future install PREFIX=/opt/aux/m68k-apple-aux

CMD ["bash"]
