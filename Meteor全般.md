## serverとclientについて
- 今回はclientとserverにフォルダを分割して、それぞれのコードを別々に記載
- クライント側のデータ保管はminimongo、サーバー側はMongo Dbが用いられる
- デフォルトではautopublishという機能が有効になっているため、minimongoとmongoDBが自動的に同期される
- autopublishが無効になっている場合に、サーバー側Mongo DBのデータをViewで用いるには、 該当のコレクションをサーバー側で `publish` して、クライアント側で `subscribe` する必要がある
- サーバー側でメソッドを宣言することで、クライアント側から `Meteor.call` により呼び出せる

## Viewの構成について
- 別ファイルにテンプレートとして記載して、そのテンプレートを `{{> テンプレート名}}` で呼び出す
- `{{if hoge}}` `{{else}}` `{{/if}}` という形でif節がつかえる
- パスは `{{pathFor ファイル名}}` で呼び出す
- cssファイルはlessファイルを作成して `global.less` から呼び出すのがスマート

## jsファイルとViewの連携
- `Template.テンプレート名.helpers` をJSファイルに記載することで、そのテンプレートから呼び出せる変数を定義できる
- `Template.テンプレート名.events` と記載することで、そのテンプレートから呼び出せるイベントを定義できる

## routingについて
- Iron router がデファクトスタンダードなライブラリ
- ルートファイルを作ってそこにルーティングを記載
- 動的なルーティングの記載の仕方は下記(Contracts collectionからそのidのURLが作られる)
```
Router.map(function() {
  this.route('view4', {
    path: 'contract/:_id',
    data: function() { return Contracts.findOne({_id: this.params._id});}
  });
});
```

## コマンドライン
- `meteor` で立ち上がる
- `MONGO URL` を環境変数として設定すると、meteorが立ち上がる際のMongoを指定できる(指定しない場合はMeteor用のMongoが立ち上がる)
- Metero用のmongoに入るには、 `meteor mongo` で入れる
- コマンドラインツールは、 `meteor shell` で入れる