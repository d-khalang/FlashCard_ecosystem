# Mini App image: the built frontend plus the API. Build context is the repo root:
#   docker build -f miniapp/Dockerfile -t flashcard-miniapp .
# Base images are pinned by digest (Dependabot bumps them). Tags: node:22-slim, python:3.12-slim
FROM node:22-slim@sha256:be979e5523c76fa4d5ca4ebd3099078f220aa47ec39c48ad5b5df9314debd6eb AS web
WORKDIR /web
COPY miniapp/package.json miniapp/package-lock.json ./
RUN npm ci
COPY miniapp/index.html miniapp/vite.config.ts miniapp/tsconfig.json ./
COPY miniapp/public public/
COPY miniapp/src src/
RUN npm run build

FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
WORKDIR /app
ENV PYTHONUNBUFFERED=1 IN_DOCKER=1 MINIAPP_STATIC_DIR=/app/web
COPY flashcard-project/requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt
COPY flashcard-project/pyproject.toml .
COPY flashcard-project/src/ src/
RUN pip install --no-cache-dir --no-deps .
COPY --from=web /web/dist web/
USER 10001:10001
CMD ["flashcard-miniapp"]
