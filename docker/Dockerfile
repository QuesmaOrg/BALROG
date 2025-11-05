FROM nvidia/cuda:12.1.1-cudnn8-devel-ubuntu22.04

RUN apt-get update && apt-get install -y \
    python3.10 \
    python3.10-dev \
    python3.10-venv \
    python3-pip \
    unzip \
    vim \
    tmux \
    git \
    build-essential \
    libglib2.0-dev \
    ninja-build \
    curl \
    wget

ENV DEBIAN_FRONTEND=noninteractive

# Install uv
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
ENV PATH="/root/.cargo/bin:$PATH"

# Set python3.10 as default
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.10 1 && \
    update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 1

# Install ipython and ipdb globally with uv
RUN uv pip install --system ipython ipdb

COPY . /opt/balrog/

WORKDIR /opt/balrog

# Install the package with uv
RUN uv pip install --system .
RUN balrog-post-install

CMD ["/bin/bash"]
