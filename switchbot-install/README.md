SwitchBot Bluetooth シーリングライト / シーリングライト Pro
Home Assistant Core 2026.12.2 用（PySwitchbot 3.8.4）

1. Home Assistant のバックアップを作成してください。既存のカスタム版がある場合は別の場所に退避します。
2. switchbot.zip を展開し、custom_components/switchbot を configuration.yaml のあるフォルダの custom_components 内に置きます。
   Home Assistant OS での配置例は /config/custom_components/switchbot/manifest.json です。
3. Home Assistant を再起動します。既存の Bluetooth 連携の削除や再登録は不要です。
4. 通常点灯で明るさを37%、色温度を3600Kに設定し、状態が反映されたら Home Assistant で消灯し、通常のオンで確認します。
   再点灯時に片方だけ指定すると、もう片方に保存値を使います。記録がない場合は標準の点灯処理を使います。
   常夜灯での消灯は保存対象外です。壁スイッチによる電源復帰、リモコンでの点灯には介入しません。

このカスタム版は SwitchBot Bluetooth 連携全体に対して標準版より優先されます。
Core 更新時には互換性をご確認ください。標準版に戻すには、追加した switchbot フォルダを
custom_components 外に移動し、Home Assistant を再起動してください。

### 2026.12.2.2

シーリングライトのオン・オフは Bluetooth の応答を待たずに Home Assistant の状態に反映します。
通信中は最新の操作を表示し、処理終了時には機器から取得した状態に合わせます。
状態変化を条件にした自動化も実機の動作より先に開始することがあります。
