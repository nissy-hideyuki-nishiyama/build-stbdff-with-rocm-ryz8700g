# Stabledifusion+ComfyUI でアニメ風イラストを生成する環境構築ガイド
## 目的
- Stabledifusion+ComfyUIでアニメ風イラストを生成し、キャラクターデザインまでできるようにする
- 生成したイラストを基に、さらに詳細なデザインやバリエーションを作成できるようにする
- NVIDIA GPUを活用して高速に画像生成を行う

## 前提条件
- 基本的なLinuxコマンドの知識があること
- DockerおよびDocker Composeがインストールされていること。Linux版Dockerの使用経験があると望ましい
- NVIDIA GPU搭載のPCがあること。AMD GPUの場合はROCm対応の環境が必要です。
- NvidiaもAMDも最新の安定板はDockerイメージで提供しており、これを利用することで環境構築が容易になる
- NvidiaもAMDもLinux版の開発は主にUbuntuベースで行われているため、Ubuntu系のディストリビューションを使用することを推奨します。ここでは、Ubuntu 24.04 LTSを想定しています。

## 今回作成する環境
### システム構成
- Ubuntu 24.04.3 LTS: 画像生成ホスト
  - 2025/12時点のStable Diffusion + ComfyUI(Core:0.4.0+Frontend:1.34.8)
  - Python 3.12
  - Docker 24.x
  - Docker Compose 2.x
  - NVIDIAドライバ 580.95.x（NVIDIA GPUの場合）
  - CUDA 13.x（NVIDIA GPUの場合）
  - git 2.39.x
- Webブラウザが使えるPCやタブレット: ComfyUIの操作用

### DockerホストとDockerコンテナの構成
- Dockerホスト側の共有ボリューム: 下記の用途で使用する。これによって、Dockerコンテナの再作成やアップデート時にもデータを保持できる
- 共有ボリュームは、ユーザーのホームディレクトリ以下に作成することを推奨します。例えば、`${HOME}/comfy_data/`以下に各種ディレクトリを作成します。

|Dockerホスト側の共有ディレクトリ|Dockerコンテナ側のディレクトリパス|説明|
|---|---|---|
|${HOME}/comfy_data/models|/app/ComfyUI/models|モデルデータの保存用|
|${HOME}/comfy_data/custom_nodes|/app/ComfyUI/custom_nodes||カスタムノードの保存用|
|${HOME}/comfy_data/outputs|/app/ComfyUI/outputs|生成画像の保存用|
|${HOME}/comfy_data/users|/app/ComfyUI/users/|(オプション)ユーザーデータ保存用|

## 環境構築手順
### 1. Ubuntu 24.04 LTSのインストール
- 公式サイトからISOイメージをダウンロードし、PCにインストールします。
- インストール中に必要なパッケージやドライバを選択しますが、後でDockerイメージ内で設定するため、最小限のインストールで問題ありません。
- カーネルやパッケージは最新の安定版に更新しておきます。
- gitなどの基本的なツールもインストールしておくと便利です。
```bash
sudo apt update
sudo apt upgrade -y
```

### 2. DockerおよびDocker Composeのインストール
- 公式ドキュメントに従い、DockerとDocker Composeをインストールします。Docker自体は最新のものでなくても動作するので、Ubuntuが提供するパッケージを利用しても構いません。
- 公式手順: https://docs.docker.com/engine/install/ubuntu/
- 公式手順: https://docs.docker.com/compose/install/
- インストール後、`docker --version`および`docker-compose --version`コマンドで正しくインストールされていることを確認します。

### 3. NVIDIAドライバとDockerのNVIDIAコンテナツールキットのインストール
- DockerホストとなるUbuntuマシンにNVIDIA GPUドライバとNVIDIAコンテナツールキットの順番でインストールします。
  - NVIDIA GPUドライバ: open kernel module と proprietary kernel module があるが、RTX2xxx以降はopen kernel moduleを推奨(NVIDIA公認)
  - NVIDIAコンテナツールキット
  - (オプション。画像生成AIだけなら不要) CUDAツールキット
- NVIDIA GPUを使用する場合、公式ドキュメントに従い、NVIDIAドライバとNVIDIAコンテナツールキットをインストールします。
- 公式手順: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker
- インストール後、`nvidia-smi`コマンドでGPUが認識されていることを確認します。
```bash
nvidia-smi
Sun Jan  4 17:59:30 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.95.05              Driver Version: 590.44.01      CUDA Version: 13.1     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 5070 Ti     On  |   00000000:01:00.0 Off |                  N/A |
|  0%   28C    P8             11W /  250W |     245MiB /  16303MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            2131      G   /usr/lib/xorg/Xorg                        4MiB |
|    0   N/A  N/A            5452      C   python3                                 222MiB |
+-----------------------------------------------------------------------------------------+
```

### 4. Dockerホスト側の共有ボリュームの作成
- ここまではDockerホスト側での準備です。主にUbuntuのセットアップとNVIDIAドライバのインストールを行いました。ここからいよいよDockerコンテナのセットアップに入ります。
- 生成したイラストやモデルデータを保存するための共有ボリュームを作成します。以下のコマンドで必要なディレクトリを作成します。
```bash
mkdir -p ${HOME}/comfy_data/models
mkdir -p ${HOME}/comfy_data/custom_nodes
mkdir -p ${HOME}/comfy_data/outputs
mkdir -p ${HOME}/comfy_data/users
```

### 5. 本リポジトリのクローン
- GitHubから本リポジトリをクローンします。
```bash
mkdir -p ${HOME}/workdir
cd ${HOME}/workdir
git clone　xxxxx
cd build-stbdff-with-rocm-ryz8700g
```

### 6. Cuda版のDockerイメージのビルド
- 本リポジトリの`nvidia`ディレクトリに移動し、以下のコマンドでDockerイメージをビルドします。
```bash
cd nvidia
docker build -t comfyui-cuda:latest .
```
- ビルドが完了したら、`docker images`コマンドで`comfyui-cuda:latest`イメージが作成されていることを確認します。
```bash
docker images comfyui-cuda
REPOSITORY     TAG       IMAGE ID       CREATED      SIZE
comfyui-cuda   latest    4101c77e1282   2 days ago   14.6GB
```

### 7. Dockerコンテナの起動
- 以下のコマンドでDockerコンテナを起動します。共有ボリュームをマウントし、NVIDIA GPUを使用するように設定します。
```bash
docker run -d --name comfyui-cuda \
  --gpus all \
  -p 8288:8288 \
  -v ${HOME}/comfy_data/models:/app/ComfyUI/models \
  -v ${HOME}/comfy_data/custom_nodes:/app/ComfyUI/custom_nodes \
  -v ${HOME}/comfy_data/outputs:/app/ComfyUI/outputs \
  -v ${HOME}/comfy_data/users:/app/ComfyUI/users \
  comfyui-cuda:latest
```
- コンテナが正常に起動していることを確認します。
```bash
docker ps
CONTAINER ID   IMAGE                 COMMAND                   CREATED      STATUS       PORTS                                         NAMES
e9ac5830b81e   comfyui-cuda:latest   "/opt/nvidia/nvidia_…"   2 days ago   Up 2 hours   0.0.0.0:8288->8288/tcp, [::]:8288->8288/tcp   comfyui_cuda
```

### 8. ComfyUIへのアクセス
- Webブラウザを開き、`http://<DockerホストのIPアドレス>:8288`にアクセスします。ComfyUIのインターフェースが表示されるはずです。
- ここから、Stabledifusionモデルを使用してアニメ風イラストの生成を開始できます。

### 9. ComfyUI-Managerのインストール
- ComfyUIのカスタムノード管理ツールであるComfyUI-Managerをインストールします。これにより、ノードの追加や管理が容易になります。
- 共有ボリュームにある`custom_nodes`ディレクトリにComfyUI-Managerをクローンします。Dockerコンテナに入って操作するか、ホスト側で直接操作します。ファイルの権限問題の煩わしさを避けたい場合は、コンテナ内で操作することを推奨します。
```bash
docker exec -it comfyui_cuda /bin/bash
cd /app/ComfyUI/custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager.git
```
- コンテナを再起動して、ComfyUI-Managerが認識されるようにします。
```bash
docker restart comfyui_cuda
```
- ComfyUIのインターフェースに戻り、ComfyUI-Managerが正しくインストールされていることを確認します。WEB UIの左上に「ComfyUI-Manager」のメニューが表示されていれば成功です。

### 10. モデルの追加
- ComfyUIの`models`ディレクトリにStabledifusionのアニメ風イラスト生成モデルを追加します。この作業はDockerホスト側で行います。
- これらの操作は、Dockerホスト側の共有ボリュームに直接ファイルを配置することで行います。 ここでは下記のモデルを参考に説明します。
  - [cagliostrolab/animagine-xl-4.0 (約7GB)](https://huggingface.co/cagliostrolab/animagine-xl-4.0)
```bash
wget https://huggingface.co/cagliostrolab/animagine-xl-4.0/resolve/main/animagine-xl-4.0.safetensors -O ${HOME}/comfy_data/models/animagine-xl-4.0.safetensors
```

### 11. ComfyUIの再起動
- モデルを追加した後、ComfyUIを再起動して新しいモデルを認識させます。
```bash
docker restart comfyui_cuda
```

### 12. 画像生成の開始
- ComfyUIのインターフェースに戻り、新しいモデルが利用可能になっていることを確認します。
- 画像生成ノードを配置し、アニメ風イラストの生成を開始します。生成された画像は、共有ボリュームの`outputs`ディレクトリに保存されます。


## Dockerfile と docker-compose.yml を使った環境構築

- 上記の 6-8(6を除く) までのインストール・構築手順を Dockerfile に纏めている。9-10は個別にDockerホストで実施する
- 上記の 9 の環境変数を設定したコンテナ起動を、docker-compose.yml に纏めている

1. 上記の 1-5 までをDockerホスト(Ubuntuマシン)上で実施する
2. 上記の 9-10 をDockerホスト(Ubuntuマシン)上で実施する
3. 作業ディレクトリに移動し、Dockerイメージをビルドし、「comfyui-cuda:latest」というタグでイメージを保存する。これは、上記の6-8の作業をまとめて実施することと同等である
```bash
cd ${HOME}/workdir/build-stbdff-with-rocm-ryz8700g/nvidia
docker build -t comfyui-cuda:latest .
```
4. ComfyUI を上記でビルドしたDockerイメージからDockerコンテナとして起動する
```bash
docker compose up -d
```
5. ブラウザで ComfyUI (http://127.0.0.1:8288/ または http://[DockerホストのUbuntuのIP]:8288/) にアクセスして、ComfyUI の GUI が表示されることを確認する


## トラブルシューティング
- コンテナが起動しない場合、`docker logs comfyui_cuda`コマンドでログを確認し、エラーメッセージをチェックします。
- GPUが認識されない場合、NVIDIAドライバとコンテナツールキットのインストールを再確認します。
- モデルが読み込まれない場合、モデルファイルの配置場所とファイル名を確認します。
