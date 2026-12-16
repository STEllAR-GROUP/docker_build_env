.. Copyright (c) 2007-2015 Louisiana State University

   Distributed under the Boost Software License, Version 1.0. (See accompanying
   file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt)

*****
 Docker HPX Build Environment
*****

|images_status|

.. |images_status| image:: https://github.com/STEllAR-GROUP/docker_build_env/actions/workflows/images.yml/badge.svg?branch=master
     :target: https://github.com/STEllAR-GROUP/docker_build_env/actions/workflows/images.yml
     :alt: HPX Build Environment master branch build status

This repository automatically builds and tests a docker image that is suitable
to build HPX.

It gets built, tested and deployed with
`GitHub Actions <https://github.com/STEllAR-GROUP/docker_build_env/actions/workflows/images.yml>`_.

If successfully built and tested, the final image gets deployed to Docker
and can be accessed with the image name **stellargroup/build_env:latest**.
