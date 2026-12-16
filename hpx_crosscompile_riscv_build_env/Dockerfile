# Copyright (c) 2026 TheHPXProject
#
# Distributed under the Boost Software License, Version 1.0. (See accompanying
# file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt)

# Cross-compiling HPX for 64-bit RISC-V and running it with QEMU. The libraries
# for the target are Debian's own packages for riscv64 (in the standard
# directories, /usr/lib/riscv64-linux-gnu), so QEMU finds them without options.

# The images built from this Dockerfile are versioned with an incrementing
# number in .circleci/config.yml. The version is set in the environment variable
# IMAGE_NAME_VERSIONED.
#
# IMPORTANT: Unless you are 100% sure that the changes to this file will produce
# an image that is compatible with the previous image please increment the
# version!  Incrementing the version means that the image used for e.g. HPX CI
# can be updated and tested in a separate PR without risking breaking open pull
# request builds.

FROM debian:trixie

ENV DEBIAN_FRONTEND=noninteractive

RUN dpkg --add-architecture riscv64 && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates cmake curl git jq ninja-build pkg-config python3 \
        unzip wget \
        g++-14 g++-14-riscv64-linux-gnu gdb-multiarch qemu-user \
        libasio-dev \
        libboost-context-dev:riscv64 libboost1.83-dev:riscv64 \
        libhwloc-dev:riscv64 libstdc++6:riscv64 && \
    rm -rf /var/lib/apt/lists/*

ENV CC=riscv64-linux-gnu-gcc-14
ENV CXX=riscv64-linux-gnu-g++-14

# fail here if programs for the target don't compile or run
RUN cd /tmp && \
    printf '#include <iostream>\nint main() { std::cout << __riscv_xlen << std::endl; }\n' > test.cpp && \
    $CXX test.cpp -o test && \
    test "$(qemu-riscv64 ./test)" = 64 && \
    rm test.cpp test
