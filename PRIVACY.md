# Vigilink Hub Privacy Policy

[日本語は下にあります](#vigilink-hub-プライバシーポリシー)

Effective date: 2027-01-01. This policy applies to version 1.0.3 and later of the Vigilink Hub software published by VigilinkSoft. See [Earlier versions](#earlier-versions) for version 1.0.0.

## Summary

Vigilink Hub runs on the customer's own server, next to an Nx Witness server. **VigilinkSoft does not automatically receive any data from it.** It has no telemetry, analytics, advertising, cloud service or online license check. Data stays on the customer's server, or goes only to the destinations the customer configures. The customer who operates the software controls that data.

## Data stored on the customer's server

| Data | Contents | Retention |
|---|---|---|
| Settings and backups | Nx Witness user name and password (the password is encrypted, see below), names of users allowed to sign in, camera and device names, IP addresses, rules, floor map images | Settings: until changed or deleted. Backups: 14 generations by default (configurable) |
| Audit trail | Date and time, user name, source IP address, operation, changed settings (password values are not recorded) | 90 days by default (configurable, 1 to 3650 days) |
| Rule execution history | Date and time, rule name, trigger, source (such as an IP address), result | Same as above |
| Health monitoring history | Camera and device names, IP addresses, status changes, availability | Same as above |
| Log files | Operation, errors, user names and IP addresses. The parameters of received notifications are written only when the log level is set to "Detailed" | 10 MB x 5 generations by default (configurable) |
| License agreement acceptance | User name, source IP address, date and time | Until the data folder is deleted |
| License | License ID, customer name, computer name, hashed hardware identifiers | Until the data folder is deleted |
| Tamper detection reference (optional, off by default) | Low-resolution edge maps and statistics derived from camera images. The camera images themselves are not stored | Until relearned or the data folder is deleted |

- The software does not record or store video. Still images used for tamper detection are processed in memory and discarded. Snapshots requested by an administrator are sent to that administrator's browser.
- Passwords used to sign in to the admin screen are checked by Nx Witness and are not stored.
- The stored Nx Witness password is encrypted with AES-256-GCM using a key unique to each server. On Windows the key is protected by the operating system (DPAPI); on Ubuntu it is a file that only root can read. The key is not included in backups.
- Other data is not encrypted by the software itself. It is protected by file permissions. Use disk encryption of the operating system (such as BitLocker) if you need encryption of the whole data.

## Data transmitted

Data is sent only to the following destinations.

| Destination | Data | When |
|---|---|---|
| Nx Witness server on the same computer | Sign-in information, events (including values from notifications), camera setting changes, the address of this Hub | During normal operation |
| Other Vigilink Hub servers of the same customer | Settings (including the Nx Witness password), floor maps, license | Only if primary and standby servers are configured (HTTPS) |
| Syslog server chosen by the customer (TLS) | Monitoring results, logs, audit trail, execution history, texts set in rules, as selected | Only if enabled. Encrypted with TLS 1.2 or later, and the server certificate is verified |
| Syslog server chosen by the customer (UDP, not encrypted) | Only the names and states of cameras and devices, and the computer name. Logs, audit trail, execution history and texts set in rules, which may contain personal information, are never sent over UDP | Only if the customer selects UDP |
| Prometheus server chosen by the customer | Operating information including camera and device names | Only if enabled, and only to allowed IP addresses. HTTPS is available; HTTP is not encrypted |
| Modbus and monitored devices | Communication required for control and monitoring | Only if configured |
| USB memory stick | Nx Witness server logs (not encrypted) | When a stick with the designated folder is inserted (can be disabled) |

Vigilink Hub also receives the following connections.

- **Admin screen**: HTTPS. The customer can disable HTTPS, but the screen then shows a warning because passwords would not be encrypted.
- **Notifications from devices**: HTTPS or HTTP. HTTP is available for devices that do not support HTTPS. Use HTTPS if notifications contain personal information.
- **Map and status pages for Nx Witness Client**: HTTPS or HTTP. They show camera and device names and states, without IP addresses or user names. When a user operates an output (DO) on these pages, the temporary Nx Witness session token of that user is also sent to the Hub to identify the user. It is not stored. Register these pages with HTTPS if outputs are operated.

## Data provided to VigilinkSoft

VigilinkSoft receives data only when the customer sends it.

- **License request file**: hashed hardware identifiers, computer name, operating system, software version, registered license information and the history of license registration attempts. Used only to issue, reissue and manage licenses.
- **Inquiries**: information the customer chooses to send, such as logs. Used only to answer the inquiry.

VigilinkSoft does not sell this information.

## Controls and deletion

- Each feature, the retention periods, the number of backups and the log level can be changed in the admin screen.
- Uninstalling keeps the data. To delete it on Windows, delete `C:\ProgramData\VigilinkHub\` after uninstalling. On Ubuntu, use `sudo apt purge vigilink`.
- On Windows the data folder can be opened only by Administrators and SYSTEM. On Ubuntu the settings can be read only by root.

## Earlier versions

In version 1.0.0, the Nx Witness password is stored without encryption in the settings and backups (protected by file permissions), and the Syslog function sends the selected data, including logs and the audit trail, over unencrypted UDP. Update to version 1.0.3 or later. Passwords already stored in the settings and backups on the server are encrypted automatically after the update. Backups downloaded to other places are not changed: delete them if they are no longer needed.

## Contact and changes

Contact: see the contact address in the [End User License Agreement](EULA.en.txt). If this policy changes, the new version is published at this same address.

---

# Vigilink Hub プライバシーポリシー

施行日: 2027-01-01。このポリシーは、VigilinkSoft が公開するソフトウェア Vigilink Hub の 1.0.3 以降に適用します。1.0.0 については「[以前の版](#以前の版)」を参照してください。

## 概要

Vigilink Hub は、お客様のサーバー(Nx Witness サーバーと同じ PC)で動きます。**VigilinkSoft がデータを自動で受け取ることはありません。** 利用状況の収集・分析・広告・クラウドサービス・オンラインでのライセンス確認の機能はありません。データはお客様のサーバーに残るか、お客様が設定した送り先にだけ送られます。データは、本ソフトウェアを運用するお客様が管理します。

## お客様のサーバーに保存するデータ

| データ | 内容 | 保存期間 |
|---|---|---|
| 設定とバックアップ | Nx Witness のユーザー名とパスワード(パスワードは暗号化。下記)、ログインできるユーザー名、カメラ・機器の名前、IP アドレス、ルール、フロア図の画像 | 設定: 変更・削除するまで。バックアップ: 既定 14 世代(変更可) |
| 操作履歴 | 日時、ユーザー名、送信元の IP アドレス、操作、変更した設定(パスワードの値は残しません) | 既定 90 日(1〜3650 日で変更可) |
| ルールの実行履歴 | 日時、ルール名、きっかけ、送信元(IP アドレスなど)、結果 | 同上 |
| 状態監視の履歴 | カメラ・機器の名前、IP アドレス、状態の変化、稼働率 | 同上 |
| ログ | 動作、エラー、ユーザー名、IP アドレス。受信した通知のパラメータは、記録する内容を「詳細」にした場合だけ記録します | 既定 10 MB × 5 世代(変更可) |
| 使用許諾契約の同意 | ユーザー名、送信元の IP アドレス、日時 | データのフォルダーを削除するまで |
| ライセンス | ライセンス ID、お客様名、コンピューター名、ハードウェアの識別情報(ハッシュ化したもの) | データのフォルダーを削除するまで |
| 妨害の判定の基準(任意。既定は無効) | カメラの画像から求めた、低解像度の輪郭の情報と統計値。カメラの画像そのものは保存しません | 覚え直すか、データのフォルダーを削除するまで |

- 映像の録画・保存は行いません。妨害の判定に使う静止画は、メモリー上で処理して破棄します。管理者が取得したスナップショットは、その管理者のブラウザーに送ります。
- 管理画面へのログインのパスワードは Nx Witness で確認し、保存しません。
- 保存する Nx Witness のパスワードは、サーバーごとの鍵を使い、AES-256-GCM で暗号化します。鍵は、Windows では OS の仕組み(DPAPI)で保護し、Ubuntu では root だけが読めるファイルに置きます。鍵はバックアップに入りません。
- それ以外のデータは、本ソフトウェアでは暗号化せず、ファイルの権限で守ります。全体の暗号化が必要な場合は、OS のディスクの暗号化(BitLocker など)を使ってください。

## 送信するデータ

次の送り先にだけ送ります。

| 送り先 | データ | 送るとき |
|---|---|---|
| 同じ PC の Nx Witness サーバー | ログインの情報、イベント(通知の値を含む)、カメラの設定の変更、この Hub の場所 | 通常の動作 |
| 同じお客様のほかの Vigilink Hub | 設定(Nx Witness のパスワードを含む)、フロア図、ライセンス | 代表と予備を設定した場合だけ(HTTPS) |
| お客様が指定した Syslog サーバー(TLS) | 選んだ内容(監視の結果、ログ、操作履歴、実行履歴、ルールで設定した文章) | 有効にした場合だけ。TLS 1.2 以上で暗号化し、送り先の証明書を確かめます |
| お客様が指定した Syslog サーバー(UDP。暗号化されません) | カメラ・機器の名前と状態、コンピューター名だけ。個人情報を含むことがあるログ・操作履歴・実行履歴・ルールで設定した文章は、UDP では送りません | お客様が UDP を選んだ場合だけ |
| お客様が指定した Prometheus サーバー | カメラ・機器の名前を含む稼働情報 | 有効にした場合だけ。許可した IP アドレスにだけ。HTTPS を使えます(HTTP は暗号化されません) |
| Modbus 機器・監視対象の機器 | 制御・監視に必要な通信 | 設定した場合だけ |
| USB メモリ | Nx Witness のサーバーログ(暗号化されません) | 指定のフォルダーがある USB メモリを挿したとき(無効にできます) |

このほか、Vigilink Hub は次の接続を受け付けます。

- **管理画面**: HTTPS。お客様の設定で無効にもできますが、パスワードが暗号化されなくなるため、画面に警告を表示します。
- **機器からの通知**: HTTPS または HTTP。HTTP は、HTTPS に対応していない機器のためのものです。通知に個人情報を含める場合は HTTPS を使ってください。
- **Nx Witness Client 向けのマップ・状態の画面**: HTTPS または HTTP。カメラ・機器の名前と状態を表示します(IP アドレスとユーザー名は表示しません)。これらの画面で出力(DO)を操作したときは、操作した人を確かめるため、その人の Nx Witness の一時的なログイン情報(セッションのトークン)も Hub に送ります。保存はしません。出力を操作する場合は、HTTPS の URL を登録してください。

## VigilinkSoft が受け取るデータ

お客様が送った場合にだけ受け取ります。

- **ライセンスリクエストのファイル**: ハードウェアの識別情報(ハッシュ化したもの)、コンピューター名、OS、本ソフトウェアのバージョン、登録済みのライセンスの情報、ライセンスの登録を試みた記録。ライセンスの発行・再発行・管理の目的にだけ使用します。
- **お問い合わせ**: ログなど、お客様が選んで送った情報。お問い合わせへの回答の目的にだけ使用します。

受け取った情報を販売することはありません。

## 設定と削除

- 各機能の有効・無効、保存期間、バックアップの世代数、ログの記録内容は、管理画面で変更できます。
- アンインストールしてもデータは残ります。削除する場合、Windows ではアンインストールの後に `C:\ProgramData\VigilinkHub\` を削除してください。Ubuntu では `sudo apt purge vigilink` を使ってください。
- Windows のデータのフォルダーは Administrators と SYSTEM だけが、Ubuntu の設定は root だけが読めます。

## 以前の版

1.0.0 では、Nx Witness のパスワードを設定とバックアップに暗号化せずに保存し(ファイルの権限で保護)、Syslog 送信では、ログや操作履歴を含む選んだ内容を、暗号化しない UDP で送ります。1.0.3 以降に更新してください。サーバーの設定とバックアップに保存済みのパスワードは、更新後に自動で暗号化します。別の場所にダウンロードしたバックアップは変わらないため、不要なものは削除してください。

## お問い合わせと変更

お問い合わせ先は、[使用許諾契約書](EULA.ja.txt)に記載しています。このポリシーを変更した場合は、同じ場所に新しい版を公開します。
