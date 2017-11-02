ここから実際に、Django Oscar の Sandbox サイトを構築、<br>
構築する環境は以下となります。<br>

サーバ：Ubuntu 14.04TLS（on Vagrant）<br>
Python 3.6.3（2017年11月1日時点の最新バージョン）<br>
Django 1.11.6（2017年11月1日時点の最新バージョン）<br>
ECパッケージ：Django Oscar 1.2+（現時点の最新バージョン）<br>
決済モジュール：django-oscar-paypal 0.9.7（現時点の最新バージョン）<br>
<br>　
以降、次のような手順で進めていきます。<br>
<br>
1. サーバの初期設定<br>
1.1. 最低限のライブラリをインストール<br>
1.2. MySQL をインストール<br>
1.3. データベースを作成<br>
1.4. pip をインストール<br>
1.5. virtualenv, virtualenvwrapper をインストール<br>
2. Sandbox サイト（Django Oscar）の作成<br>
2.1. Django Oscar プロジェクトを構築<br>
2.2. Runserver で起動<br>