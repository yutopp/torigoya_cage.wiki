Ja

torigoya_cageはオンラインコンパイラのバックエンドのプログラムです．

**これ以降は古い情報のため，近いうちに書き直す予定です．**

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
開発はホストマシンで行い，デバッグやテストは仮想環境で行うことをおすすめします．ホスティングは実機でも仮想環境でも可能です．

実機で行う場合は，`Ubuntu 14.04 64bit`環境のみサポートされています．

仮想環境で行う場合は，ホストマシンでは`VirtualBox`と`Vagrant`がインストールされている必要があります．`torigoya_cage`ディレクトリ上で，`vagrant up`と`vagrant ssh`を行い仮想環境に接続した後，`cd /vagrant`で`torigoya_cage`と同等のディレクトリに移動してください．

#### 実行
`host.build.sh`がビルド，`host.run.sh`が起動のスクリプトです．
実機，もしくは仮想環境上で，順にこのスクリプトを実行すると，バックエンドのホスティングが可能です．
***実機で実行する場合は，データの消失に注意して下さい．***

#### テスト
リポジトリの配置をした後，`torigoya_cage`ディレクトリ上で，`vagrant up`と`vagrant ssh`を行い，`cd /vagrant`で移動して下さい．

(**Releaseモードでのみ**)Vagrantでは，`port: 23432`を開放するので，外部からは`localhost:23432`で利用する事ができます．

また，テストを行う前に，`torigoya_factory`が起動しているかを確認して下さい．("torigoya_factory の開発"を参照)

`host.unittest.sh`がユニットテストを行うスクリプトです．仮想環境上でこのスクリプトを実行し，PASSになれば，cage自体のテストは成功です．

`host.systemtest.sh`はシステム全体のテストを行うスクリプトです．実際に`torigoya_factory`と`torigoya_proc_profiles`のデータを利用し，全処理系が正しく動作するかテストを行います．仮想環境上でこのスクリプトを実行し，PASSになれば，cageは正常に動作します．

### torigoya_factory の開発
#### デバッグ用の起動方法
[torigoya_factory / README.md : Debugging](https://github.com/yutopp/torigoya_factory/blob/master/README.md#debugging) を実行して下さい．

上記の方法で`torigoya_factory`を起動すると，`torigoya_cage`のVM内から`torigoya_factory`と通信が出来るようになります．
また，ホストマシンから`torigoya_factory`へのアクセスは，`http://localhost:58080/`と`http://localhost:50080/`で可能です．

### torigoya_proc_profiles の開発


### torigoya_package_scripts の開発
[スクリプトの書き方](https://github.com/yutopp/torigoya_package_scripts/wiki)

