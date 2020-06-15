![Troubleshooting](https://user-images.githubusercontent.com/37757984/83675362-babad680-a58d-11ea-8d3c-3481080eb400.png)

[◄ ホーム](../wiki)

# 警告
* [プロセス間の通信問題](../wiki/Troubleshooting#communication-issue-between-processes)

### CANエラー
* [CAN エラー: 接続を確認]()
* [レーダー通信問題](../wiki/Troubleshooting#radar-communication-issue)
* [ハーネスボックスエラー](../wiki/Troubleshooting#harness-box-error)

# プロセス間の通信問題
このエラーはいくつかのことを意味します。本質的には、すべての正しいプロセスがコンマ2にブロードキャストされていないことを意味します。

## 共通の問題

### フロントフレームがブロードキャストしない

まれに、ドライバに面したカメラコネクタが緩むことがあります。これが起こると、フロントフレームはブロードキャストを停止し、`プロセス間の通信問題`エラーが発生します。設定 -> デバイス -> ドライバーカメラビュー`にアクセスして、ドライバーカメラがまだ動作しているかどうかを確認してください。

### 実行されていないプロセスがあります。

デバイス上で `release2` 以外のものを実行している場合、フォークのメンテナが何かを見逃したか、DBC ファイルにエラーがある可能性があります。チェックする良い方法は、デバイスに SSH 接続して tmux と入力することです。

## CAN エラー

端末が正常に受信できていないというメッセージが出ています。通常は接続の緩みを直すことで解決します。

See [Fixing a Connection Issue](https://github.com/commaai/openpilot/wiki/Troubleshooting#fixing-a-connection-issue)

## レーダー通信問題

これは、レーダーについているCANバスが正しく受信されていないことを意味し、多くの場合、どこかでケーブルが緩んでいることを意味します。

See [Fixing a Connection Issue](https://github.com/commaai/openpilot/wiki/Troubleshooting#fixing-a-connection-issue)

## ハーネスボックスエラー

レーダーエラーに似ていますが、これはCANバスがデバイスによって受信されていないことを意味します。

See [Fixing a Connection Issue](https://github.com/commaai/openpilot/wiki/Troubleshooting#fixing-a-connection-issue)

# ハードウェア

## Fixing a Connection Issue

Disconnect and reconnect every connector from every plug. Ensure each plug is firmly seated in its respective connector. Do this for everything! The comma power v2, the harness box, and the USB-C cable to the comma two.

If the error still persists, try flipping the USB-C connection on the comma two. Sometimes the device will only accept all data lines from a certain direction of USB-C.

If this doesn't fix the issue, it is possible to purchase replacement cables and A-B compare them to the included ones.

### Errors Relating to CAN
* [Anker USB-C Cable - similar length to included cable](https://www.amazon.com/gp/product/B076D76DRQ)
* [Angled USB-C Cable - slightly shorter than included cable](https://www.amazon.com/gp/product/B07VMKRKBR)

### Car Unrecognized (Issues with FW Query)
* [7ft Ethernet Cable](https://www.amazon.com/Monoprice-Cat5e-Ethernet-Patch-Cable/dp/B00ACR5P60)
* [10ft Ethernet Cable](https://www.amazon.com/Monoprice-Cat5e-Ethernet-Patch-Cable/dp/B00ACR5P60)

If none of this resolves the issue, it is most likely a bad harness box. Email support@comma.ai for further assistance, listing the things you tried.

## EON Fan Constantly Running

SSH into your device, and attempt to manually control the fan using this command.

```cd /data/openpilot && PYTHONPATH=/data/openpilot python -c 'from selfdrive.thermald import setup_eon_fan, set_eon_fan; setup_eon_fan(); set_eon_fan(1);' ```

The value in the set_eon_fan function is the fan speed, anywhere between 0 and 3 (zero being off and 3 being the highest). Start with setting 1 and then set 0. (You will get a message about permission denied but the command still runs)

If your fan turns off when setting it to 0, then it is working properly. If it remains on, then you need a replacement fan module.

## ファン

一定のファンの動作

まずは手動でファンを制御しようとすることから始めましょう。コマンドを掘り起こしてみましょう
CC ラインは時々変な状態になり、コマンドをオフにしようとしてもオンのままになることがあります。
これで調整してみてください。
cd /data/openpilot && PYTHONPATH=/data/openpilot python -c 'from selfdrive.thermald import setup_eon_fan, set_eon_fan; setup_eon_fan(); set_eon_fan(1); ' 
set_eon_fan 関数の値はファンの速度で、0 から 3 の間の任意の値です（0 がオフ、3 が最高）。最初に 1 を設定してから 0 を設定してください。