ここから実際に、Django Oscar の Sandbox サイトを構築、<br>
構築する環境は以下となります。

サーバ：Ubuntu 14.04TLS（on Vagrant）
Python 3.6.3（2017年11月1日時点の最新バージョン）
Django 1.11.6（2017年11月1日時点の最新バージョン）
ECパッケージ：Django Oscar 1.2+（現時点の最新バージョン）
決済モジュール：django-oscar-paypal 0.9.7（現時点の最新バージョン）
　
以降、次のような手順で進めていきます。

1. サーバの初期設定
1.1. 最低限のライブラリをインストール
1.2. MySQL をインストール
1.3. データベースを作成
1.4. pip をインストール
1.5. virtualenv, virtualenvwrapper をインストール
2. Sandbox サイト（Django Oscar）の作成
2.1. Django Oscar プロジェクトを構築
2.2. Runserver で起動