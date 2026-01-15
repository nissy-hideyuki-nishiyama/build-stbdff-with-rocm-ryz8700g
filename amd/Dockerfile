# ベースイメージ: ROCm 7.1とPyTorchがプリインストールされた公式イメージ
# ※ rocm/pytorch:latest は 7.x系を指していることが多いですが、正確なタグを推奨
# FROM rocm/pytorch:rocm7.1_ubuntu24.04_py3.12_pytorch_release_2.8.0
FROM rocm/pytorch:rocm7.1_ubuntu24.04_py3.12_pytorch_release_2.9.1

# 必要なパッケージのインストール
RUN apt update && apt install -y tree vim \
    && rm -rf /var/lib/apt/lists/*

# コンテナ内の作業ディレクトリを設定
WORKDIR /app

# 1. 仮想環境(venv)の作成
# ComfyUI-Managerで導入できるカスタムノードはvenv環境を前提としているものが多いため、ここでvenvを作成しておく
# すでにROCm版のPytorchのDickerイメージは /opt/venv/bin 以下を利用するvenv環境で起動している
# RUN python3 -m venv /app/.venv --system-site-packages

# 2. 環境変数の設定 (重要)
# これにより、以降のRUNコマンドやコンテナ起動時の「python」がvenv内のものを指すようになります
# すでにROCm版のPytorchのDickerイメージは venv環境にPATHを通していた
# PATH=/opt/venv/bin:/opt/rocm/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# ENV PATH="/app/.venv/bin:$PATH"

# ComfyUIのクローンと初期セットアップ
RUN git clone https://github.com/comfyanonymous/ComfyUI.git /app/ComfyUI
WORKDIR /app/ComfyUI

# 必要な依存関係をインストール
# PyTorch/Torchvisionはベースイメージにあるため除外。それ以外のStable Diffusion/ComfyUIに必要なものをインストール。
# requirements_gpu.txt を使用するか、requirements.txtからtorch関連を除外する
RUN grep -vE 'torch$|torchvision$|torchaudio$' requirements.txt > temp_requirements.txt \
    && pip install --no-cache-dir -r temp_requirements.txt \
    # && pip uninstall -y torch torchvision torchaudio \
    && pip install --no-cache-dir \
        huggingface-hub \
        diffusers \
        accelerate \
        transformers \
        safetensors
    # ComfyUI ManagerはDockerホスト側の共有ボリュームにインストールする
    # && git clone https://github.com/Comfy-Org/ComfyUI-Manager.git custom_nodes/ComfyUI-Manager \
    # && pip install --no-cache-dir -r ./custom_nodes/ComfyUI-Manager/requirements.txt

# 補足的な依存関係のインストール（例：一部のカスタムノードで必要）
# ComfyUIのオリジナルのrequirements.txtに含まれていないものをこちらで追加
COPY requirements_extra.txt .
RUN if [ -f requirements_extra.txt ]; then cat requirements_extra.txt && pip install --no-cache-dir -r requirements_extra.txt; fi

# Numpyy2.x系と相性が悪いので、Numpy1.x系にダウングレードする
RUN pip install "numpy<2"

# エントリポイントの作成 (WebUI起動スクリプト)
# --listen 0.0.0.0 で外部からアクセス可能にする
# --port 8188 はデフォルトだが明示
# ENTRYPOINT ["python3", "main.py", "--listen", "0.0.0.0", "--port", "8188", "--lowvram", "--cpu-vae"]
