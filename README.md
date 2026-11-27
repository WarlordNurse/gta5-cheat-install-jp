<div align="center">

# GTA5 チート 導入

**入れ方から設定まで。外部オーバーレイ方式の導入手順をまとめました。**

<p><a href="https://github.com/WarlordNurse/gta5-cheat-install-jp/releases/latest"><img src="https://img.shields.io/badge/%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89-1.4.2-e0a83a?style=for-the-badge&logoColor=0d1117" alt="ダウンロード"></a></p>

パスワード <code>oujOmkANqa</code>

![platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0d1117?style=flat-square)
![level](https://img.shields.io/badge/level-beginner%20ok-2ea043?style=flat-square)
![mode](https://img.shields.io/badge/mode-external-0d1117?style=flat-square)

</div>

---

## はじめに

GTA5 のチートは「DLL を入れる」「ランチャーを経由する」など手順が幅広く、
最初の 1 回でつまずく人が多いです。ここでは**外部オーバーレイ方式**だけを扱います。

ゲーム本体のフォルダに何も入れないので、失敗してもゲーム側は壊れません。
消したいときはフォルダを消すだけです。

---

## 画面

![menu](img/menu.png)

---

## 手順の全体像

1. アーカイブを展開
2. exe を管理者として実行
3. ゲームをボーダーレスで起動
4. `INSERT` でメニュー、設定は `config` に保存

所要 3 分。再起動は不要です。

---

## 取得

**[ビルドを取得](https://github.com/WarlordNurse/gta5-cheat-install-jp/releases/latest)**

- パスワード: `oujOmkANqa`
- SHA-256: リリースノート

くわしい手順は [docs/INSTALL.md](docs/INSTALL.md) に、つまずきやすい点は
[docs/INSTALL.md#症状別](docs/INSTALL.md) にまとめています。

---

## 設定の考え方

| 項目 | 最初の値 | 意味 |
|---|---|---|
| `smoothing` | 5.0 | 大きいほどゆっくり吸い付く |
| `fov` | 90 | 反応する角度。狭いほど自然 |
| `esp_distance` | 300 | 表示する距離 (m) |
| `hotkey` | INSERT | メニュー呼び出し |

最初は既定のままで構いません。慣れてから詰めてください。

---

## よくあるつまずき

- **ESP が出ない** → 管理者権限で実行していない
- **メニューが出ない** → ゲームがフルスクリーン排他
- **設定が保存されない** → OneDrive 配下に置いている

---

## 更新履歴

### 1.4.2
- レーダー描画の抜けを修正

[CHANGELOG.md](CHANGELOG.md) に過去分。

---

## 注意

オンライン利用は自己責任です。
