# Plain Python base: the browser is installed below by the playwright version
# pinned in uv.lock, so there is no second version to keep in sync.
FROM python:3.12-bookworm

# Outside $HOME, so the browser is found when running as the host user.
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright

WORKDIR /app

# Install locked dependencies first so they cache independently of source changes.
COPY pyproject.toml uv.lock ./
RUN pip install --no-cache-dir uv \
    && uv export --frozen --no-emit-project --no-hashes -o /tmp/requirements.txt \
    && pip install --no-cache-dir -r /tmp/requirements.txt \
    && playwright install --with-deps chromium

COPY . .

CMD ["pytest", "-m", "smoke"]
