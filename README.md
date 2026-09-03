# string0

## 1. 概要

質点・バネ・ダンパモデルによる力学シミュレーション（ゴムシミュレータ）の第1段階として、頂点バッファオブジェクト (VBO) とシェーダ (GLSL) を用いて質点群およびそれらを結ぶ線分を描画し、マウスドラッグによる質点の選択・移動を行う対話的スケルトンプログラムです。

本プログラムは、以下のブログ記事の解説のために提供されています。

- [ひものシミュレーション 1](https://tokoik.github.io/blog/2011/11/29/seminar.html)


## 動作環境

- CMake 3.22 以上
- C++17 に対応した C++ コンパイラ (MSVC, GCC, Clang など)
- OpenGL 2.1 以上 (GLSL 1.20 以上)
- 依存ライブラリ: GLEW, FreeGLUT (CMake の FetchContent により自動取得されます)

## ビルド手順

### Windows (Visual Studio)

```powershell
cmake -B build
cmake --build build --config Release
```

### Linux / macOS

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## 起動方法

ビルド完了後、実行ファイルと同じディレクトリに必要なシェーダファイル（`point.vert`, `point.frag`, `force.vert`）が自動的にコピーされます。

### Windows

```powershell
.\build\Release\string0.exe
```

### Linux / macOS

```bash
./build/string0
```

## 操作方法

- **マウス左ドラッグ**: 点の選択および位置の移動
- **q / Q / Esc**: プログラムの終了

## プログラムの解説

1. **頂点バッファオブジェクト (VBO) の作成**:
   - `PointBuffer` クラスにおいて、初期位置として配置された質点群を VBO に格納します。
2. **点と線分の描画**:
   - 単一の VBO データを用いて、`GL_LINE_STRIP` による線分描画と `GL_POINTS` による質点描画をシェーダを通じて行います。
3. **対話的な頂点ピックと移動**:
   - マウスクリック位置と質点の座標を比較して最近傍の質点を検出し（`pick()` メソッド）、ドラッグ操作に応じて `glBufferSubData()` により VBO 内の頂点座標を直接更新します（`move()` メソッド）。
