FROM --platform=linux/x86_64 locustio/locust@sha256:5ea4d8105c344ca6064ab34cd604d3d85ebfbba8b928e3a403a768576203fd08

# 作業ディレクトリを設定
WORKDIR /src

# 依存関係をインストール
COPY ./src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# テストスクリプトをコピー
COPY ./src/ .

# 必要なポートを公開
EXPOSE 8089
EXPOSE 5557
EXPOSE 5558


