FROM --platform=linux/x86_64 locustio/locust@sha256:9dd87640cce4fb863828f2a0c743edc8165ad5e13a1690f7ba2a71fc4c9e1081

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


