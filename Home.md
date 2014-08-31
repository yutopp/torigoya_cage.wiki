Ja

torigoya_cageはオンラインコンパイラのバックエンドのプログラムです．

## バックエンドを開発する
torigoya_cageのデバッグ方法をここで記述します．
鳥小屋に言語処理系やライブラリを追加する場合もこの章を参照して下さい．

まず，バックエンドの開発に必要なリポジトリは以下になります．
* [yutopp/torigoya_cage · GitHub](https://github.com/yutopp/torigoya_cage)
    * ユーザーのプログラムを実行するサーバを提供します
* [yutopp/torigoya_factory · GitHub](https://github.com/yutopp/torigoya_factory)
    * 言語処理系やライブラリをビルドしパッケージを作成するサーバを提供します．パッケージリポジトリとしても動作します．
* [yutopp/torigoya_proc_profiles · GitHub](https://github.com/yutopp/torigoya_proc_profiles)
    * 言語ごとの設定を記述します．
* [yutopp/torigoya_package_scripts · GitHub](https://github.com/yutopp/torigoya_package_scripts)
    * 言語処理系やライブラリのパッケージングスクリプトを記述します．