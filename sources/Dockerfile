FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
# pip is left unpinned on purpose: always take the latest security fixes.
# hadolint ignore=DL3013
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY . .

# Fixed numeric UID so the container user is the same on every host. Nothing is
# written at run time (the root filesystem is read-only), so no file is chown'ed.
RUN groupadd --system --gid 10001 app && \
    useradd --system --uid 10001 --gid 10001 --no-create-home app
USER 10001

# No .pyc files: the image is read-only at run time.
ENV PYTHONDONTWRITEBYTECODE=1

EXPOSE 8100
# Worker heartbeat files go to /dev/shm (a tmpfs even with a read-only root).
# The control socket (gunicorn 25+, `gunicornc`) would be created under the
# user's home directory, which does not exist; nothing uses it, so it is off.
CMD ["gunicorn", "--workers=2", "--worker-tmp-dir=/dev/shm", "--no-control-socket", "--bind=0.0.0.0:8100", "wsgi:application"]
