# Dockerfile

# NVIDIA公式のCUDA 13.1.0ベースイメージを使用 (Ubuntu 24.04)
# RTX 5000番台は新しいCUDAを必要とするため、バージョンは適宜最新のものに更新してください
FROM nvidia/cuda:13.1.0-devel-ubuntu24.04

# 必要なパッケージのインストール
RUN apt update && apt install -y \
    python3.12 python3.12-venv python3-pip git build-essential wget tree \
    && rm -rf /var/lib/apt/lists/*

# Pythonエイリアスとpipのアップグレード
# RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.12 1 \
#     && update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 1 \
#     && pip install --upgrade pip

# 作業ディレクトリの設定
WORKDIR /app

# 1. 仮想環境(venv)の作成
# ComfyUI-Managerで導入できるカスタムノードはvenv環境を前提としているものが多いため、ここでvenvを作成しておく
RUN python3 -m venv /app/.venv

# 2. 環境変数の設定 (重要)
# これにより、以降のRUNコマンドやコンテナ起動時の「python」がvenv内のものを指すようになります
ENV PATH="/app/.venv/bin:$PATH"

# ComfyUIのクローン
RUN git clone https://github.com/comfyanonymous/ComfyUI.git /app/ComfyUI
# 作業ディレクトリをComfyUIフォルダに移動
WORKDIR /app/ComfyUI

# PyTorchのインストール
# CUDA 13.0.2対応のPyTorchをインストール（RTX 5070 Tiに対応）
# RUN pip install --break-system-packages torch==2.9.1 torchvision torchaudio --index-url https://download.pytorch.org/whl/cu130
RUN pip install torch==2.9.1 torchvision torchaudio --index-url https://download.pytorch.org/whl/cu130

# ComfyUIの依存関係のインストール
RUN pip install -r requirements.txt

# ComfyUI ManagerはDockerホスト側の共有ボリュームで入れる想定のため、ここではインストールしない
# RUN git clone https://github.com/Comfy-Org/ComfyUI-Manager.git custom_nodes/ComfyUI-Manager \
#     && pip install --no-cache-dir -r ./custom_nodes/ComfyUI-Manager/requirements.txt

# Manager本体はマウントで入れるが、依存ライブラリだけはイメージに入れておく
# RUN pip install GitPython

# 補足的な依存関係のインストール（例：一部のカスタムノードで必要）
# ComfyUIのオリジナルのrequirements.txtに含まれていないものをこちらで追加
COPY requirements_extra.txt .
RUN if [ -f requirements_extra.txt ]; then cat requirements_extra.txt && pip install --no-cache-dir -r requirements_extra.txt; fi

# Web UIのポートを公開
EXPOSE 8288

# 起動コマンド
CMD ["python3", "main.py", "--fp32-text-enc", "--fp8_e4m3fn-unet", "--listen", "0.0.0.0", "--port", "8288"]