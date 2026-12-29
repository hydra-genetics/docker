ARG VERSION=1.2.0

# The build-stage image:
FROM continuumio/miniconda3:25.3.1-1 AS build

ARG VERSION

RUN conda install -c conda-forge conda-libmamba-solver && \
    conda config --set solver libmamba && \
    conda create --name hydra -c bioconda -c conda-forge \
        methbat=${VERSION}

# The runtime-stage image; the methbat binary is statically
# linked, so no additional libraries are needed.
FROM debian:bookworm-slim AS runtime

ARG VERSION

################## METADATA ######################
LABEL maintainer="andrei.guliaev@scilifelab.uu.se"
LABEL version=${VERSION}
LABEL methbat=${VERSION}

# Create a non-root user/group with fixed UID/GID
RUN groupadd --gid 1000 hydra && \
    useradd --uid 1000 --gid 1000 --create-home --shell /bin/bash hydra

# Copy the Conda environment from the build stage (owned by root,
# read-only for the hydra user) and update PATH to make methbat
# available without explicit activation
COPY --from=build /opt/conda/envs/hydra/ /opt/conda/envs/hydra/
ENV PATH=/opt/conda/envs/hydra/bin:${PATH}

USER 1000:1000
