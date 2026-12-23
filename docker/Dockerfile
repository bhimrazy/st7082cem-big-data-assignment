FROM ghcr.io/astral-sh/uv:0.11.8@sha256:3b7b60a81d3c57ef471703e5c83fd4aaa33abcd403596fb22ab07db85ae91347 AS uv

FROM spark:4.3.0-python3@sha256:9da102b29976107b8c165ce16937741812b0d3de593d0e4aaf514ec002d1899a

COPY --from=uv /uv /usr/local/bin/uv

USER root
# Build the venv on the image's own Python; --frozen fails if uv.lock is out of date with pyproject.toml.
ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_PYTHON=/usr/bin/python3 \
    UV_PYTHON_DOWNLOADS=never \
    UV_LINK_MODE=copy \
    UV_NO_CACHE=1
COPY pyproject.toml uv.lock /tmp/notebook/
RUN cd /tmp/notebook \
 && uv sync --frozen --no-install-project \
 && rm -rf /tmp/notebook \
 && mkdir -p /home/spark /lab \
 && chown spark:spark /home/spark /lab \
 && chown -R spark:spark /opt/venv
COPY log4j2.properties /opt/spark/conf/log4j2.properties

USER spark
# The image ships PySpark under SPARK_HOME rather than as an installed package, and gives the spark user no home directory.
ENV HOME=/home/spark \
    PATH=/opt/venv/bin:$PATH \
    PYTHONPATH=/opt/spark/python:/opt/spark/python/lib/py4j-0.10.9.9-src.zip
WORKDIR /lab

CMD ["jupyter", "lab", "--ip=0.0.0.0", "--no-browser", "--ServerApp.root_dir=/lab", "--IdentityProvider.token="]
