# Ubuntu 24.04.3 + Docker + Dockerコンテナ( Stablediffusion + ComfyUI )の構築手順
## 経緯
- Ryzen 7 8700G でローカル画像生成AIの環境を構築に挑戦した
  1. Windows 11 の WSL2 で、Ubuntu 24.04.3を動かして、ROCm版の環境構築を試したが、2週間程格闘したが、行き詰まり、純粋なLinux環境で構築することに方針を変更する
  2. 調べていくと、AMDもNVIDIAも公式では、Dockerイメージでpythorchと自社VGAドライバーを提供しており、Dockerコンテナでの環境構築が推奨されている
  3. Dockerコンテナなら、Dockerホストの環境も汚染されることはないので、Dockerコンテナで画像生成AI環境を構築することに決定する
  4. まずは、ROCm版で画像生成AI環境を構築した。APUの内蔵GPUで画像生成するため、1画像に1-2分かかるので、これで1週間程、実験していた
- RTX 5700 Ti を購入する
  6. 画像生成の沼にはまって、グラフィックカードの購入を決めた。生成AIでは圧倒的にNVIDIAが速い&16GBのVRAMが良いということで、お財布と相談して、Geforce RTX5070 Tiで環境構築することにする
  7. そして、ROCm版およびCUDA版の環境構築ができ、まずまず動いているので、情勢整理も兼ねて、githubに残した　(今、ここ -2025/12-)

## 本ドキュメントの対象者

- Linuxの基礎的なコマンドが使える人
  - Ubuntuをインストールできる
  - debパッケージをaptコマンドでインストールできる
  - 一通りのファイル操作や編集ができる
- Dockerを使える人
  - Dockerコマンドをオンラインヘルプみながら使える
  - Dockerファイル、doker-compose が何者かわかる
  - Dockerファイルを理解し、Dockerイメージをカスタマイズ、ビルドできる
- 画像生成AI(Stablediffusion+ComfyUI)を理解している
  - pytorch, stablediffusion, ComfyUI のそれぞれの役目と関係がわかる
  - ChatGPTなどの公開されている画像生成AIで、なにかしらのプロンプトを入力して、画像を生成したことがある
 
上記のことについては、詳しいサイトがいっぱいあるので、そちらを参照して下さい。
本サイトは、Dockerコンテナによる Stablediffusion + ComfyUI の環境構築がメインです。


## 著者の環境(2025/12時点)

- 画像生成AIマシン: Ubuntu 24.04.3
  - ROCm版Dockerコンテナ : rocm/pytorch:rocm7.1_ubuntu24.04_py3.12_pytorch_release_2.8.0
  - CUDA版Dockerコンテナ : nvidia/cuda:13.0.2-devel-ubuntu24.04 + python-3.12.3 + pytorch_2.9.1
  - Stablediffusion + ComfyUI 環境
  ```bash
  ${HOME}/workdir/
    ├── build-stbdff-with-rocm-ryz8700g : 本リポジトリ
    │   ├── README.md
    │   ├── amd
    │   │   ├── Dockerfile               : Dockerファイル
    │   │   ├── README.md
    │   │   ├── docker-compose.mine.yml  : 個人用docker composeファイル。NFS共有ディレクトリを利用するように一部変更している
    │   │   ├── docker-compose.yml       : Ubuntu で閉じた環境
    │   │   └── requirements_extra.txt   : ComffyUIの初回インストール時に必要になった追加パッケージを記述した
    │   └── nvidia
    │       ├── Dockerfile
    │       ├── Dockerfile.20251214
    │       ├── README.md
    │       ├── docker-compose-mine.yml
    │       ├── docker-compose.yml
    │       └── requirements_extra.txt
    ├── common
    │   └── comfy_data
    │       ├── models
    │       │   ├── checkpoints : SSDの容量節約のため、ROCm版とCUDA版で共有する。
    │       │   └── loras       : 同上
    │       └── output
    ├── cuda
    │   └── comfy_data
    │       └── custom_nodes    : ComfyUI-Mannagerで管理するカスタムノードは微妙にずれるため、個別に管理する
    └── rocm
        └── comfy_data
            └── custom_nodes    : 同上  
  ```
- SAMBA・NFS共有サーバ: TrueNAS 25.04.3
  ‐ 生成された画像をNFSマウントしたディレクトリ(/mnt/comfy_data)に保存する
  - タブレットPCやほかのWindows PCからこのディレクトリをSAMBA経由で閲覧できる
- Windows 11
  - vsCodeのRemote-SSHで、画像生成AIマシンをメンテナンス・管理する
  - WEBブラウザで、ComfyUIに接続し、生成ジョブやプロンプト入力を実行する
