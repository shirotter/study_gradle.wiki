# Gradleの開発を始めるまで

[jdk download]: http://www.oracle.com/technetwork/java/javase/downloads/index.html
[eclipse.org]: http://www.eclipse.org/downloads/
[pleiades]: http://mergedoc.sourceforge.jp/

Macでアプリケーションの開発を開始するまでの手順を記載する。

## Javaの設定

1. JDKの最新版をインストール。
    * Macへのインストールには以下の方法がある。(どちらでも良い)
        * [Oracle公式][jdk download]からパッケージをダウンロードしてインストール。
        * Homebrewでインストール。
1. 環境変数(JAVA_HOME)の設定。

    ```sh
    $ vi ~/.bash_profile # or .bashrc

        # 追記
        export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)

    # 設定の再読込
    $ source ~/.bash_profile
    ```

## ダウンロード

1. [eclipse.org]からバイナリをダウンロードする。
    * CUIアプリ作成: Eclipse IDE for Java Developers
    * CUI or Webアプリ作成: Eclipse IDE for Java EE Developers
        * 困ったら後者で問題なし。
1. バイナリを任意のディレクトリに展開する。

    ```sh
    $ tar xzvf ${eclipse_tar_gz} -C ${eclipse_home}
    ```

## 日本語化

MergedocのPleiadesプラグインを使ってEclipseを日本語化する。

1. [pleiades]からPleiadesプラグインをダウンロード。
    * 安定版と最新版があるが最新版でよい。
1. zipファイルを解凍。

    ```sh
    $ unzip pleiades.zip -d pleiades
    ```

1. プラグインをEclipseにコピー。

    ```sh
    $ cd pleiades
    $ cp -ir features/* ${eclipse_home}/features/
    $ cp -ir plugins/* ${eclipse_home/plugins/
    ```

## eclipse.iniの設定

eclipse.iniは以下のコマンドで編集。

```sh
$ vi ${eclipse_home}/Eclipse.app/Contents/MacOS/eclipse.ini
```

### メモリ使用量の設定

デフォルト設定のメモリ使用量では、ページングが発生する可能性が大きいため、Eclipseが確保するメモリ量を変更する。

```sh
# 任意のサイズに変更(ms/mxを同一値にする)
-XX:MaxPermSize=${perm_size}m  # クラスファイル格納領域
-Xms${min_mem_size}m           # Eclipse起動時のヒープサイズ(オブジェクト格納領域)
-Xmx${max_mem_size}m           # Eclipseの最大ヒープサイズ
```

### Pleiades(日本語化)の有効化

PleiadesプラグインがEclipse起動時に読み込まれるようにする。

```sh
# 追記
-javaagent:../../../plugins/jp.sourceforge.mergedoc.pleiades/pleiades.jar
```

## 起動

### by Finder

${eclipse_home}/Eclipse.appをダブルクリック。

### by Terminal

以下のコマンドを実行。

```sh
open ${eclipse_home}/Eclipse.app
```

## ソースコードを書き始めるまで

1. ソースコードをGitクローン。
1. 次のコマンドを実行する。

    ```sh
    $ cd ${project_home}             # クローンしたパス
    $ ./gradlew                      # Gradle Wrapperのインストール
    $ ./gradlew cleanEclipse eclipse
    ```

1. Eclipseを起動し、ワークスペースのパスを設定。
    * ワークスペースは、Eclipseの作業台のようなもの。ここにEclipseの設定などが配置される。
    (ソースコードはこのディレクトリに存在しなくても良い)
        * プログラム言語レベルやプラグインなどの設定を共有する範囲でワークスペースを複数作って切り替えたりする。(人やプロジェクトによる)
        * 切り替えはいつでも可能。
1. 右上の「ワークベンチ」をクリック。
1. メニューバー「help」->「Eclipseマーケットプレイス」を開く。
    1. "gradle"を検索。
    1. "Gradle Integration for Eclipse"をインストール。
        * "Spring-*"というオプション扱いのコンポーネントは不要。(Springフレームワーク開発のみ利用)
    1. Eclipseを再起動。
1. 同様の手順で「Minimalist Gradle Editor]をインストール。
1. Gradleプロジェクトをインポート。
    1. プロジェクト・エクスプローラー上で右クリック -> [インポート] -> [インポート]を選択。
    1. "gradle"で検索して、[Gradleプロジェクト]を選択。
    1. [ルート・フォルダー]にGradleプロジェクトのルートディレクトリを設定し、[モデルのビルド]を実行。
    1. 検索された「Gradleプロジェクト」にチェックを入れる。
    1. [完了]ボタンをクリック。
1. コードフォーマット設定を行う。
    * [環境設定] -> [一般 - エディター - テキスト・エディター] -> "タブでスペースを挿入"をチェック
    * フォーマッターの設定
        1. [環境設定] -> [Java - コード・スタイル - フォーマッター] -> [プロファイルの編集] -> "タブポリシー"を「スペースのみ」に変更
        1. "'switch'本文内のステートメント"にチェック
        1. プロファイル名をデフォルトから変更して保存

## 書いたソースの動作を確認する

### Eclipseからの動作確認

Eclipseからアプリケーションを実行することで、その場でアプリケーションの動作を確認したり、デバッグすることができる。

* アプリケーションの実行
    * Javaファイル(.java)を右クリック -> [実行] -> [Javaアプリケーション]を選択。
    * 一度実行した実行タスクはEclipseメニューバーのアイコンから再実行が可能。
* デバッグの実行
    1. デバッグしたソースコードの行番号をダブルクリックしてマークを付ける。
    1. Javaファイル(.java)を右クリック -> [デバッグ] -> [Javaアプリケーション]を選択。
    1. 停止したソースコード上から「ステップイン」「ステップ・オーバー」でソースコードを1行ずつ動作し、不具合の原因などを探る。
    1. 「再開」ボタンを押せば実行が再開される。(次のマークまで通常通り処理が実行される)
    1. デバッグ画面を抜けたい場合は右上のタブから「Java EE」などのパースペクティブを選択する。
    1.  一度実行したデバッグタスクはEclipseメニューバーの虫アイコンから再実行が可能。

### コマンドラインから実行

Gradleから直接アプリケーションを起動したり、成果物を生成し、それを使ってアプリケーションを実行することが出来る。

* Gradleから直接アプリケーションを実行

    ```sh
    $ cd ${project_home}
    $ ./gradlew run
    ```

* 成果物からアプリケーションを実行(推奨)

    ```sh
    $ cd ${project_home}
    $ ./gradlew distZip
    $ unzip build/distributions/${zip_file} -d ~/tmp
    $ cd ~/tmp
    $ ./${project_name}/bin/${project_name}(.bat)
    ```

## Eclipseのtips

### プロジェクト・エクスプローラーに依存関係のライブラリ(.jar)ファイルが表示されないようにする。

1. メニューバー[ウィンドウ] -> [ビューの表示] -> [その他] を選択。
1. 「パッケージ・エクスプローラー」を検索し、選択。
1. 「パッケージ・エクスプローラー」を「プロジェクト・エクスプローラー」の位置までドラッグして移動。

### Gradleに定義した依存関係がEclipseに反映されない場合の対応

自動リフレッシュ設定にしていてもbuild.gradleファイルの依存関係を自動で取り込まない場合がある。
(EclipseのGradleプラグインの不具合?)

その場合は以下の操作を行うことで解決する。

1. Eclipseを閉じる。
1. 次のコマンドを実行。

    ```sh
    $ cd ${project_home}
    $ ./gradlew cleanEclipse eclipse
    ```

1. 再度Eclipseを起動。
