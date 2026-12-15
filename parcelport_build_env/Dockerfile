# Copyright (c) 2026 Hartmut Kaiser
#
# Distributed under the Boost Software License, Version 1.0. (See accompanying
# file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt)

# The HPX build environment with the communication libraries of the MPI,
# OpenSHMEM, GASNet, LCI, and LCW parcelports (LCI and LCW themselves are
# fetched by HPX):
#
#   /opt/ucx        UCX
#   /opt/openmpi    Open MPI with OpenSHMEM (OSHMEM), both using this UCX
#   /opt/gasnet     GASNet-EX with the mpi (using this Open MPI), smp, and udp
#                   conduits
#   /opt/libfabric  libfabric with the tcp and shm providers, for LCI
#
# The Open MPI of the base image (Ubuntu's) stays installed, the one in
# /opt/openmpi comes first on all search paths.

# The images built from this Dockerfile are versioned with an incrementing
# number in .circleci/config.yml. The version is set in the environment variable
# IMAGE_NAME_VERSIONED.
#
# IMPORTANT: Unless you are 100% sure that the changes to this file will produce
# an image that is compatible with the previous image please increment the
# version!  Incrementing the version means that the image used for e.g. HPX CI
# can be updated and tested in a separate PR without risking breaking open pull
# request builds.

FROM docker.io/stellargroup/build_env:24

# OpenSHMEM runs on UCX only. The images are used on single machines without a
# fast network: no verbs or rdmacm transports.
RUN cd /tmp && \
    wget -q https://github.com/openucx/ucx/releases/download/v1.19.0/ucx-1.19.0.tar.gz -O ucx.tar.gz && \
    echo "9af07d55281059542f20c5b411db668643543174e51ac71f53f7ac839164f285  ucx.tar.gz" | sha256sum --check --status && \
    mkdir ucx && tar --no-same-owner --strip-components=1 -C ucx -xf ucx.tar.gz && \
    cd ucx && \
    CC=gcc CXX=g++ ./configure --prefix=/opt/ucx \
        --enable-mt --disable-assertions --disable-logging --disable-debug \
        --without-verbs --without-rdmacm --without-cuda --without-rocm \
        --without-go --without-java --disable-openmp && \
    make -j "$(nproc)" && make install && \
    cd /tmp && rm -rf ucx ucx.tar.gz

# The bundled hwloc, libevent, PMIx, and PRRTE are used, independent of the
# versions in the base image
RUN cd /tmp && \
    wget -q https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.10.tar.bz2 -O openmpi.tar.bz2 && \
    echo "0acecc4fc218e5debdbcb8a41d182c6b0f1d29393015ed763b2a91d5d7374cc6  openmpi.tar.bz2" | sha256sum --check --status && \
    mkdir openmpi && tar --no-same-owner --strip-components=1 -C openmpi -xf openmpi.tar.bz2 && \
    cd openmpi && \
    CC=gcc CXX=g++ ./configure --prefix=/opt/openmpi --with-ucx=/opt/ucx \
        --with-hwloc=internal --with-libevent=internal --with-pmix=internal \
        --with-prrte=internal --disable-mpi-fortran --enable-oshmem && \
    make -j "$(nproc)" && make install && \
    cd /tmp && rm -rf openmpi openmpi.tar.bz2

ENV PATH="/opt/openmpi/bin:/opt/ucx/bin:$PATH"
ENV LD_LIBRARY_PATH=/opt/openmpi/lib:/opt/ucx/lib
ENV PKG_CONFIG_PATH=/opt/openmpi/lib/pkgconfig:/opt/ucx/lib/pkgconfig:/opt/gasnet/lib/pkgconfig
ENV MPI_HOME=/opt/openmpi
ENV GASNET_ROOT=/opt/gasnet

# GASNet-EX is built with the compiler HPX is built with in this image (CC,
# CXX of the base image): its headers and pkg-config files have the flags and
# attributes of that compiler.
RUN cd /tmp && \
    wget -q https://gasnet.lbl.gov/EX/GASNet-2025.8.0.tar.gz -O gasnet.tar.gz && \
    echo "bd5919099477d1d2f59c247d006e9d1ac017c9190c974f5e069667418e5bf48d  gasnet.tar.gz" | sha256sum --check --status && \
    mkdir gasnet && tar --no-same-owner --strip-components=1 -C gasnet -xf gasnet.tar.gz && \
    cd gasnet && \
    export OMPI_CC="$CC" && \
    ./configure --prefix=/opt/gasnet \
        --with-c-compiler="$(which $CC)" --with-cxx-compiler="$(which $CXX)" \
        --with-cflags="-O3 -fPIC" --with-cxxflags="-O3 -fPIC" \
        --with-ldflags="-fPIC" --with-mpi-cflags="-O3 -fPIC" \
        --enable-par --enable-seq --enable-parsync --enable-pthreads \
        --with-max-pthreads-per-node=1024 --enable-segment-large \
        --enable-mpi --with-mpi-cc=/opt/openmpi/bin/mpicc \
        --enable-smp --enable-udp \
        --disable-ibv --disable-ucx --disable-ofi && \
    make -j "$(nproc)" && make install && \
    cd /tmp && rm -rf gasnet gasnet.tar.gz

# LCI needs libfabric on machines without InfiniBand. The one of the base
# image has no headers and is older than 1.12, with which LCI's small puts
# over TCP don't work.
RUN cd /tmp && \
    wget -q https://github.com/ofiwg/libfabric/releases/download/v1.22.0/libfabric-1.22.0.tar.bz2 -O libfabric.tar.bz2 && \
    echo "485e6cafa66c9e4f6aa688d2c9526e274c47fda3a783cf1dd8f7c69a07e2d5fe  libfabric.tar.bz2" | sha256sum --check --status && \
    mkdir libfabric && tar --no-same-owner --strip-components=1 -C libfabric -xf libfabric.tar.bz2 && \
    cd libfabric && \
    CC=gcc ./configure --prefix=/opt/libfabric \
        --enable-tcp --enable-shm --enable-rxm \
        --disable-verbs --disable-efa --disable-usnic --disable-psm2 \
        --disable-psm3 --disable-opx --disable-ucx --disable-sockets && \
    make -j "$(nproc)" && make install && \
    cd /tmp && rm -rf libfabric libfabric.tar.bz2

ENV PATH="/opt/libfabric/bin:$PATH"
ENV LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/libfabric/lib"
ENV PKG_CONFIG_PATH="$PKG_CONFIG_PATH:/opt/libfabric/lib/pkgconfig"
ENV OFI_ROOT=/opt/libfabric

# The CI jobs run as root on machines with fewer cores than the tests have
# processes
ENV OMPI_ALLOW_RUN_AS_ROOT=1
ENV OMPI_ALLOW_RUN_AS_ROOT_CONFIRM=1
ENV PRTE_ALLOW_RUN_AS_ROOT=1
ENV PRTE_ALLOW_RUN_AS_ROOT_CONFIRM=1
ENV PRTE_MCA_rmaps_default_mapping_policy=:oversubscribe

# IMPORTANT: Did you read the note at the top of the file?
