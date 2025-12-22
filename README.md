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
