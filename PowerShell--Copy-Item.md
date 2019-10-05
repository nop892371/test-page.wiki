Copy-Item [[-Destination] <String>] [-Confirm] [-Container] [-Credential <PSCredential>] [-Exclude <String[]>] [-Filter <String>] [-Force] [-FromSess
    ion <PSSession>] [-Include <String[]>] -LiteralPath <String[]> [-PassThru] [-Recurse] [-ToSession <PSSession>] [-UseTransaction] [-WhatIf] [<CommonPa
    rameters>]

Copy-Itemコマンドレットは、同じ名前空間内のある場所から別の場所にアイテムをコピーします。たとえば、ファイルをフォルダーにコピーできますが、ファイルを証明書ドライブにコピーできません。

このコマンドレットは、コピーされるアイテムをカットまたは削除しません。コマンドレットがコピーできる特定の項目は、Windows PowerShellプロバイダーによって異なりますthatはアイテムを公開します。たとえば、ファイルシステムドライブのファイルとディレクトリ、レジストリドライブのレジストリキーとエントリをコピーできます。

このコマンドレットは、同じコマンドでアイテムをコピーして名前を変更できます。アイテムの名前を変更するには、Destinationパラメーターの値に新しい名前を入力します。名前を変更するにはアイテムをコピーするのではなく、Rename-Itemコマンドレットを使用します。

|オプション|説明|
|---|----|
|-Confirm|コマンドレットを実行する前に確認を求められます。|
|-Container|このコマンドレットがコピー操作中にコンテナーオブジェクトを保持することを示します。|
|-Credential|このアクションを実行する権限を持つユーザーアカウントを指定します。|


[Copy-Item](https://forsenergy.com/ja-jp/windowspowershellhelp/html/2c819aec-96c0-49e9-ae3e-9a57559ec99a.htm)
