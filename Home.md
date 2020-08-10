# ちょっとした周知事項

1. tagの名前保管機能の実装について
> * 保管機能を実装するために[**mysuggest**](https://kinocolog.com/tapsuggest/)プラグインを導入
> * **mysuggest**の仕様上POSTのみでのAPI接続だったため、これをGETに変更
> * プラグインを使用する際に適切な戻り値にするため、tag.phpのGETメソッドの戻り値を修正