# Linux Education Catalog

Linux初学者・専門学校生向けに作成した、ブラウザで体験できるLinux学習教材・シミュレーターのカタログです。

各教材は個別のGitHubリポジトリで開発・管理しています。
このリポジトリでは、それぞれの教材の目的、学べる内容、推奨する学習順をまとめています。

> 多くの教材は、ブラウザ内の仮想環境で動作します。
> 実際のLinux OS、ファイル、ネットワーク、プロセスなどには変更を加えません。

---

## 教材一覧

| 分類      | 教材                  | 主な学習内容                                    | リポジトリ                                                                 | デモ                                                     |
| ------- | ------------------- | ----------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------ |
| Linux導入 | AlmaLinux インストール体験  | Linuxのインストールプロセス                          | [linux_inst_simu](https://github.com/tksarah/linux_inst_simu)         | [Open](https://tksarah.github.io/linux_inst_simu/)     |
| GUI操作   | Linux GUI Simulator | Linux GUIの基本操作、ログイン、シェル操作                 | [linux_gui_simu](https://github.com/tksarah/linux_gui_simu)           | [Open](https://tksarah.github.io/linux_gui_simu/)      |
| CLI操作   | Linux CLI 学習シミュレータ  | SSH、ファイル操作、標準入出力、ユーザー管理、権限管理              | [linux_cli_simu](https://github.com/tksarah/linux_cli_simu)           | [Open](https://tksarah.github.io/linux_cli_simu/)      |
| エディタ    | vi練習プレイグラウンド        | viのモード切り替え、カーソル移動、編集、保存・終了                | [linux_vi](https://github.com/tksarah/linux_vi)                       | [Open](https://tksarah.github.io/linux_vi/)            |
| 起動管理    | Linux Runlevel Demo | GRUB2、runlevel、systemd target、起動状態の変更     | [linux_runlevel_demo](https://github.com/tksarah/linux_runlevel_demo) | [Open](https://tksarah.github.io/linux_runlevel_demo/) |
| プロセス管理  | Linux プロセス管理シミュレータ  | ps、top、nice、renice、jobs、fg、bg、kill        | [linux_ps](https://github.com/tksarah/linux_ps)                       | [Open](https://tksarah.github.io/linux_ps/)            |
| ネットワーク  | Linux Network Lab   | nmcli、IP・DNS設定、疎通確認、障害切り分け                | [linux_network](https://github.com/tksarah/linux_network)             | [Open](https://tksarah.github.io/linux_network/)       |
| サーバー構築  | EL9 Apache 初級ラボ     | dnf、systemctl、journalctl、ss、curl、Apache構築 | [linux_server](https://github.com/tksarah/linux_server)               | [Open](https://tksarah.github.io/linux_server/)        |
| バックアップ   | Linux Backup Lab    | cp、tar、rsync、dd、cron、復元・検証                | [linux_backup](https://github.com/tksarah/linux_backup)               | [Open](https://tksarah.github.io/linux_backup/)        |
| 障害対応     | Linuxシステム管理・30分トラブルシュート演習 | Apache起動障害、ログ調査、ディスク容量不足への対応                  | [linux_system](https://github.com/tksarah/linux_system)               | Sitesで立ち上げて利用                                          |
| 実技試験    | Linux 実技試験 PoC      | SSH、ファイル操作、RPM更新、権限管理、自動採点                | [linux_exam_poc](https://github.com/tksarah/linux_exam_poc)           | 個別環境の構築が必要                                             |

> GitHub Pagesが有効になっていない教材では、デモURLが表示されない場合があります。
> その場合は、各リポジトリのREADMEに記載された手順でローカル実行してください。

---

## 推奨学習ルート

```text
1. Linuxのインストール
   linux_inst_simu
        ↓
2. Linux GUIの基本操作
   linux_gui_simu
        ↓
3. SSHとCLIの基本操作
   linux_cli_simu
        ↓
4. viによるテキスト編集
   linux_vi
        ↓
5. 起動状態とプロセス管理
   linux_runlevel_demo
   linux_ps
        ↓
6. ネットワーク設定と障害対応
   linux_network
        ↓
7. Apache Webサーバー構築
   linux_server
        ↓
8. バックアップ運用
   linux_backup
        ↓
9. システム管理トラブルシュート
   linux_system
        ↓
10. 総合実技試験
   linux_exam_poc
```

この順番は一例です。授業内容に応じて、必要な教材だけを選択して利用できます。

---

# 教材の詳細

## 1. AlmaLinux インストール体験シミュレーター

**Repository**

* [tksarah/linux_inst_simu](https://github.com/tksarah/linux_inst_simu)

**Demo**

* [https://tksarah.github.io/linux_inst_simu/](https://tksarah.github.io/linux_inst_simu/)

AlmaLinuxのインストール手順を、ブラウザ上で体験するためのシミュレーターです。

実際のPCやディスクを変更せずに、Linuxをインストールするときの画面や設定の流れを確認できます。

### 主な学習テーマ

* Linuxインストールの全体的な流れ
* インストーラー画面での基本設定
* インストール先や利用環境の考え方
* OS導入前後の基本概念

### 想定する利用場面

* Linux学習の導入
* 実機へインストールする前の事前学習
* 専門学校や研修でのデモンストレーション

---

## 2. Linux GUI Simulator

**Repository**

* [tksarah/linux_gui_simu](https://github.com/tksarah/linux_gui_simu)

**Demo**

* [https://tksarah.github.io/linux_gui_simu/](https://tksarah.github.io/linux_gui_simu/)

Linux GUIの基本操作と、GUIからシェル操作へ進む流れをブラウザ上で練習する教材です。

Linuxを初めて操作する学習者が、ログイン画面やデスクトップ操作を体験することを目的としています。

### 主な学習テーマ

* Linuxのログイン画面
* Linuxデスクトップの基本操作
* アプリケーションやターミナルの起動
* GUIとCLIの違い
* シェル操作への導入

### 想定する利用場面

* Linuxを初めて学ぶ学生向けの導入授業
* GUI操作からCLI操作へ移行する前の説明
* Linuxデスクトップ環境の紹介

---

## 3. Linux CLI 学習シミュレータ

**Repository**

* [tksarah/linux_cli_simu](https://github.com/tksarah/linux_cli_simu)

**Demo**

* [https://tksarah.github.io/linux_cli_simu/](https://tksarah.github.io/linux_cli_simu/)

初学者がブラウザだけでSSHログインとLinux基本コマンドを練習できる、授業向けのCLIシミュレーターです。

講師が授業用のJSONファイルを作成し、学習者へ配布することで、授業ごとに異なるコマンド演習を実施できます。

### 主な学習テーマ

* SSHログインとログアウト
* ホスト鍵確認とパスワード認証
* `pwd`、`ls`、`cd`、`cat`
* ファイルやディレクトリの作成
* コピー、移動、削除
* 標準入力、標準出力、標準エラー出力
* リダイレクト、パイプ、`tee`
* ユーザーとグループの管理
* `sudo`とwheelグループ
* ファイルのアクセス権
* パッケージのインストール
* コマンド実行結果と状態の判定

### 主な対応コマンド

```text
ssh
pwd
ls
cd
cat
mkdir
touch
chmod
rm
cp
mv
echo
head
tail
grep
wc
date
find
sed
awk
tee
sudo
su
dnf
useradd
passwd
userdel
id
groupadd
groupdel
usermod
whoami
hostname
exit
```

### 教材JSONで扱える内容

* 授業名
* シナリオ名
* 使用を許可するコマンド
* 学習者に提示する課題
* 実行すべきコマンド
* 実行後のカレントディレクトリ
* ファイルやディレクトリの存在確認
* ファイル内容の確認
* SSHログイン状態
* ユーザーやグループの存在確認
* sudo実行結果
* パッケージのインストール状態

### 想定する利用場面

* Linux基本コマンドの授業
* SSH接続の練習
* ユーザー・グループ管理の授業
* パーミッション演習
* 標準入出力とパイプの演習
* 実機演習前の事前練習

---

## 4. vi練習プレイグラウンド

**Repository**

* [tksarah/linux_vi](https://github.com/tksarah/linux_vi)

**Demo**

* [https://tksarah.github.io/linux_vi/](https://tksarah.github.io/linux_vi/)

Linux初学者がブラウザ上で安全にviの基本操作を練習できる静的Webアプリです。

本物のviやvimを完全に再現するものではなく、モードの切り替え、文字入力、カーソル移動、保存・終了などの基本概念を理解するための教材です。

### 主な学習テーマ

* Normalモード
* Insertモード
* Commandモード
* カーソル移動
* 文字入力
* 文字や行の削除
* 行のコピーと貼り付け
* 保存と終了

### 対応している主な操作

| 操作    | 内容                    |
| ----- | --------------------- |
| `i`   | Insertモードへ移行          |
| `a`   | カーソルの右側からInsertモードへ移行 |
| `Esc` | Normalモードへ戻る          |
| `:`   | Commandモードへ移行         |
| `h`   | 左へ移動                  |
| `j`   | 下へ移動                  |
| `k`   | 上へ移動                  |
| `l`   | 右へ移動                  |
| `x`   | 1文字削除                 |
| `dd`  | 1行削除                  |
| `yy`  | 1行コピー                 |
| `p`   | コピーした行を貼り付け           |
| `:w`  | 保存                    |
| `:q`  | 終了                    |
| `:wq` | 保存して終了                |

### 想定する利用場面

* viを初めて学ぶ学生の導入
* 実際のLinux端末を使用する前の練習
* viのモードという概念の理解
* 授業中の反復演習

---

## 5. Linux Runlevel Demo

**Repository**

* [tksarah/linux_runlevel_demo](https://github.com/tksarah/linux_runlevel_demo)

**Demo**

* [https://tksarah.github.io/linux_runlevel_demo/](https://tksarah.github.io/linux_runlevel_demo/)

Linuxのrunlevelとsystemd targetを、ブラウザ上で学ぶための静的Webアプリです。

GRUB2メニューからsystemd targetを指定して起動する流れや、起動後に`init`または`systemctl`を使ってシステム状態を変更する流れを体験できます。

### 主な学習テーマ

* GRUB2メニュー
* 起動パラメーターの編集
* runlevelの考え方
* systemd target
* rescueモード
* emergencyモード
* マルチユーザーモード
* グラフィカルモード
* シャットダウンと再起動

### runlevelとsystemdの対応例

| runlevel相当 | initコマンド | systemctlコマンド                         |
| ---------- | -------- | ------------------------------------- |
| 0          | `init 0` | `systemctl poweroff`                  |
| 1          | `init 1` | `systemctl rescue`                    |
| 3          | `init 3` | `systemctl isolate multi-user.target` |
| 5          | `init 5` | `systemctl isolate graphical.target`  |
| 6          | `init 6` | `systemctl reboot`                    |

### 対応する主なtarget

* `rescue.target`
* `emergency.target`
* `multi-user.target`
* `graphical.target`

### 想定する利用場面

* Linux起動処理の授業
* SysV initとsystemdの比較
* 障害対応モードの説明
* GRUB2からの一時的なtarget指定の練習

---

## 6. Linux プロセス管理シミュレータ

**Repository**

* [tksarah/linux_ps](https://github.com/tksarah/linux_ps)

**Demo**

* [https://tksarah.github.io/linux_ps/](https://tksarah.github.io/linux_ps/)

Linuxのプロセス管理を、ブラウザ内の仮想状態で体験するためのCLIラボです。

実際のOS上で動作しているプロセスには影響を与えずに、プロセスの確認、優先度変更、ジョブ管理、シグナル送信を練習できます。

### 主な学習テーマ

* プロセスの確認
* フォアグラウンドとバックグラウンド
* プロセス状態
* 優先度とnice値
* ジョブ管理
* シグナル
* プロセスの終了

### 主な対応コマンド・操作

* `ps`
* `ps aux`
* `ps -l`
* `top`
* `nice`
* `renice`
* `jobs`
* `fg`
* `bg`
* `kill`
* `Ctrl+C`
* `Ctrl+Z`

### 学習できるプロセス状態

| 状態  | 概要           |
| --- | ------------ |
| `R` | 実行中または実行可能   |
| `S` | 割り込み可能な待機状態  |
| `D` | 割り込み不可能な待機状態 |
| `T` | 停止状態         |
| `Z` | ゾンビプロセス      |

### 想定する利用場面

* プロセス管理の復習
* `ps`と`top`の使い分け
* ジョブ管理の授業
* シグナルとプロセス終了の説明

---

## 7. Linux Network Lab

**Repository**

* [tksarah/linux_network](https://github.com/tksarah/linux_network)

**Demo**

* [https://tksarah.github.io/linux_network/](https://tksarah.github.io/linux_network/)

AlmaLinuxやRHEL系Linuxのネットワーク設定を、ブラウザ内のCLIシミュレーターで体験する教材です。

IPアドレスやDNSの設定だけでなく、設定不良や物理接続不良を想定した障害切り分けも練習できます。

### 主な学習テーマ

* NetworkManager
* ネットワークデバイスの状態確認
* 接続プロファイルの確認
* IPアドレスの設定
* DNS設定
* ホスト名
* 名前解決
* ルーティング
* 疎通確認
* ネットワーク障害の切り分け

### 主な対応コマンド

* `nmcli device status`
* `nmcli connection show`
* `nmcli connection modify`
* `nmcli connection up`
* `ip`
* `ping`
* `nslookup`
* `dig`
* `netstat`

### 主な設定ファイル

* `/etc/NetworkManager/system-connections/*.nmconnection`
* `/etc/resolv.conf`
* `/etc/nsswitch.conf`
* `/etc/hostname`
* `/etc/hosts`

### 想定するトラブル

* IPアドレスが設定されていない
* ネットワークケーブルが接続されていない
* DNSサーバーの設定が誤っている
* 名前解決はできるが通信経路に問題がある
* 接続プロファイルが有効化されていない

### 想定する利用場面

* Linuxネットワーク設定の授業
* `nmcli`の操作練習
* DNSと名前解決の説明
* ネットワーク障害切り分け演習

---

## 8. EL9 Apache 初級ラボ

**Repository**

* [tksarah/linux_server](https://github.com/tksarah/linux_server)

**Demo**

* [https://tksarah.github.io/linux_server/](https://tksarah.github.io/linux_server/)

Enterprise Linux 9系の環境を想定し、Apache Webサーバーのインストール、起動、自動起動、確認、トラブルシューティングを練習する教材です。

すべての状態変化はブラウザ内の仮想状態で再現され、実際のホストやネットワークへは接続しません。

### 主な学習テーマ

* パッケージ更新の確認
* Apacheのインストール
* サービスの起動
* 自動起動設定
* ポートの確認
* HTTPアクセス確認
* ログ確認
* ポート競合の調査
* サービス復旧

### 主な対応コマンド

* `dnf check-update`
* `dnf install`
* `systemctl start`
* `systemctl enable`
* `systemctl status`
* `systemctl is-active`
* `systemctl is-enabled`
* `journalctl`
* `ss`
* `curl`

### 主な演習

1. `dnf check-update`と終了コードの確認
2. Apacheパッケージのインストール
3. サービスの起動と自動起動設定
4. ポート80の待ち受け確認
5. `curl`によるWebページ確認
6. `journalctl`による障害調査
7. ポート競合からのApache復旧

### 想定する利用場面

* Linuxサーバー構築の導入
* Apacheの基本操作
* systemdサービス管理
* Webサーバーのトラブルシューティング

---

## 9. Linux Backup Lab

**Repository**

* [tksarah/linux_backup](https://github.com/tksarah/linux_backup)

**Demo**

* [https://tksarah.github.io/linux_backup/](https://tksarah.github.io/linux_backup/)

Rocky Linux 9を想定し、Linux初学者がバックアップの作成、復元、同期、自動化をブラウザ内の仮想CLIで練習する教材です。

操作対象は仮想ファイルシステムに限定され、実際のPCやファイルへ影響を与えずに、バックアップの手順と検証方法を学べます。

### 主な学習テーマ

* ファイルとディレクトリのコピー
* 属性を保持したバックアップ
* gzip圧縮アーカイブの作成と復元
* 差分同期と`--delete`の安全な利用
* ファイルイメージと仮想ディスクの複製
* ハッシュによる整合性確認
* cronによるバックアップの自動化
* ログとデータ比較による実行結果の検証

### 主な対応コマンド

* `cp`
* `tar`
* `rsync`
* `dd`
* `sha256sum`
* `diff`
* `systemctl`
* `chmod`
* `crontab`

### 主な演習

1. `cp`によるファイル、ディレクトリ、属性を保持したコピー
2. `tar`による圧縮アーカイブの作成、内容確認、復元
3. `rsync`による初回バックアップと差分同期
4. `dd`によるイメージの複製とハッシュ検証
5. `cron`による定期バックアップと実行ログの確認

各演習は「調査 → 操作 → 検証」の順で進み、作成したバックアップが復元可能な状態かを確認します。

### 想定する利用場面

* Linuxバックアップの導入授業
* コピー、アーカイブ、同期方法の比較
* 復元と整合性確認の練習
* 定期バックアップの設定演習
* 実機演習前の安全な事前練習

---

## 10. Linuxシステム管理・30分トラブルシュート演習

**Repository**

* [tksarah/linux_system](https://github.com/tksarah/linux_system)

Linux初心者が、AlmaLinux 9系を模したブラウザ内の仮想端末で、システム障害の調査から復旧確認までを約30分で練習する教材です。

「状態 → ログ → 原因 → 修正 → 再確認」というトラブルシューティングの基本手順に沿って、Apacheの起動障害とディスク容量不足へ対応します。

利用時はSitesへ配備し、授業用のアクセスコードと署名鍵を環境変数として設定します。カタログには固定の公開デモURLを掲載しません。

### 主な学習テーマ

* サービス状態の確認
* systemdログからの原因調査
* Apache設定ファイルの構文確認と修正
* サービスの再起動と復旧確認
* ファイルシステム使用量の確認
* 大容量ディレクトリとファイルの絞り込み
* 不要な古いログの削除
* 修正前後を同じコマンドで比較する検証方法

### 主な対応コマンド

* `systemctl status httpd`
* `systemctl restart httpd`
* `journalctl -u httpd`
* `journalctl -xe`
* `httpd -t`
* `cat`
* `nano`
* `df -h`
* `du -sh`
* `ls -lh`
* `sudo rm`

### 主な演習

1. Apacheの状態とログを調査し、設定ファイルの誤記を特定する
2. 設定を修正して構文を検証し、Apacheを再起動する
3. `/var`の容量不足を確認し、大容量ファイルを段階的に特定する
4. 不要な古いログを削除し、空き容量が回復したことを確認する

### 想定する利用場面

* Linuxシステム管理の導入授業
* systemdサービス障害の切り分け演習
* ログを根拠にした原因調査の練習
* ディスク容量不足への対応演習
* 30分程度の総合トラブルシューティング演習

---

## 11. Linux 実技試験 PoC

**Repository**

* [tksarah/linux_exam_poc](https://github.com/tksarah/linux_exam_poc)

Linuxの実技試験をブラウザから実施し、学生ごとに独立したLinux環境を用意して、自動採点するための試験ポータルです。

静的なシミュレーターではなく、Docker、Node.js、SQLiteなどを利用して、学生ごとの実際のLinuxコンテナ環境を構築します。

### 学生向け機能

* アクセスコードによるログイン
* 問題の順番表示
* 進捗保存
* ブラウザ内ターミナル
* SSH接続先情報の表示
* 制限時間
* 自動提出
* 問題別の採点結果表示
* 採点基準別の確認結果表示

### 講師向け機能

* 学生の手動登録
* CSVによる学生一括登録
* 学生の進捗確認
* 試験環境の状態確認
* 得点と採点詳細の確認
* アクセスコードの管理
* SSHパスワードの管理
* 試験環境の再構築
* 再試験
* 結果CSVの出力

### 試験内容の例

| 問題 | 内容                      | 配点 |
| -- | ----------------------- | -: |
| 1  | AlmaLinuxへのSSH接続        | 30 |
| 2  | ファイルのコピーと削除             | 30 |
| 3  | RPM更新、所有権・権限修正、アカウント無効化 | 40 |

### システム構成

```text
Browser
  └─ Caddy
      └─ Node.js / Express
          ├─ SQLite
          └─ Docker Socket Proxy
              └─ 学生ごとの専用ネットワーク
                  ├─ Alpine Linux Client
                  └─ AlmaLinux 9 Target
```

### 主な技術要素

* Node.js
* Express
* SQLite
* Docker
* Docker Compose
* Caddy
* WebSocket
* tmux
* AlmaLinux
* Alpine Linux

### 想定する利用場面

* Linux授業の実技試験
* SSH操作の評価
* ファイル操作の評価
* ユーザーと権限管理の評価
* Linuxサーバー管理能力の確認
* 学生ごとの独立環境が必要な演習

---

# 教材の分類

## 導入教材

Linuxを初めて学習する学生向けです。

* [linux_inst_simu](https://github.com/tksarah/linux_inst_simu)
* [linux_gui_simu](https://github.com/tksarah/linux_gui_simu)

## 基本操作教材

CLI、SSH、ファイル操作、テキスト編集を学習します。

* [linux_cli_simu](https://github.com/tksarah/linux_cli_simu)
* [linux_vi](https://github.com/tksarah/linux_vi)

## システム管理教材

Linuxの起動状態やプロセスを学習します。

* [linux_runlevel_demo](https://github.com/tksarah/linux_runlevel_demo)
* [linux_ps](https://github.com/tksarah/linux_ps)

## ネットワーク・サーバー教材

ネットワーク設定、障害対応、Webサーバー構築を学習します。

* [linux_network](https://github.com/tksarah/linux_network)
* [linux_server](https://github.com/tksarah/linux_server)

## 運用・保守教材

バックアップ、復元、障害調査、システム復旧を学習します。

* [linux_backup](https://github.com/tksarah/linux_backup)
* [linux_system](https://github.com/tksarah/linux_system)

## 評価・試験教材

実際のLinux環境を利用して、学習成果を評価します。

* [linux_exam_poc](https://github.com/tksarah/linux_exam_poc)

---

# 利用上の注意

* 各教材の詳細な起動方法は、個別リポジトリのREADMEを確認してください。
* GitHub Pagesが設定されている教材は、ブラウザから直接利用できます。
* GitHub Pagesが未設定の場合は、各リポジトリをローカルへcloneして実行してください。
* `linux_system`は固定の公開デモを使用せず、利用時にSitesへ配備して、`LAB_ACCESS_CODE`と`LAB_SESSION_SECRET`を設定してください。
* ブラウザ内シミュレーターは、実際のLinuxコマンドやOSの挙動を完全に再現するものではありません。
* コマンドの基本概念や操作の流れを学ぶことを主な目的としています。
* 実技試験PoCは、Dockerなどを利用した実行環境の構築が必要です。

---

# Repository Policy

このリポジトリは、Linux教育用アプリケーションのカタログとして使用します。

各アプリケーションのソースコード、Issue、Pull Request、リリース管理は、個別のリポジトリで行います。

不具合報告や改善提案は、対象となる教材のリポジトリへ登録してください。

---

# Author

**tksarah**

* GitHub: [https://github.com/tksarah](https://github.com/tksarah)
