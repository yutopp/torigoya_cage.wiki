Ja

torigoya_cageはオンラインコンパイラのバックエンドのプログラムです．

## バックエンドを開発する
バックエンド全体の開発方法をここで記述します．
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

以上のリポジトリを以下のような構造で配置します．
```
torigoya_cage
├── torigoya_factory
│   └── torigoya_package_scripts
└── torigoya_proc_profiles
```

### torigoya_cage の開発
### torigoya_factory の開発
### torigoya_proc_profiles の開発
### torigoya_package_scripts の開発

配置をした後，`torigoya_cage`上で，`vagrant up`と`vagrant ssh`を行い，`cd /vagrant`で移動して下さい．
開発はホストマシンで行い，デバッグは仮想環境で行います．
`host.unittest.sh`がユニットテストを行うスクリプトです．仮想環境上でこのスクリプトを実行し，PASSになれば，問題ありません．
