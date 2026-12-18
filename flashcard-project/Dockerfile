# Base images are pinned by digest (Dependabot bumps them). Tag: python:3.12-slim
FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016

WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV IN_DOCKER=1

COPY requirements.txt .
# Dependencies come from the hashed lock file (see docs/cicd.md), so a rebuild gets the same packages.
RUN pip install --no-cache-dir --require-hashes -r requirements.txt

COPY pyproject.toml .
COPY src/ src/
RUN pip install --no-cache-dir --no-deps .

CMD ["flashcard-bot"]
