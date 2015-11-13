Rails
-----

* ゴール
    * [Getting Started with Rails](http://guides.rubyonrails.org/getting_started.html)に従って Rails アプリケーションを作成する。
    * [日本語のガイドがいい方はこちら](http://railsguides.jp/getting_started.html)
    * Action Controller を理解する。
    * Action View を理解する。
    * Active Record を理解する。
    * Active Support を理解する。
    * RESTful なルーティング を理解する。
    * [rails-style-guide](https://github.com/bbatsov/rails-style-guide) に目を通す。
    * [日本語訳：Railsスタイルガイド](https://github.com/miyamae/rails-style-guide)
* 参考
    * [RailsによるアジャイルWebアプリケーション開発](http://www.amazon.co.jp/Rails%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A2%E3%82%B8%E3%83%A3%E3%82%A4%E3%83%ABWeb%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E9%96%8B%E7%99%BA-Sam-Ruby/dp/4274067858/ )
    * [実践 Rails](http://www.amazon.co.jp/%E5%AE%9F%E8%B7%B5-Rails-%E2%80%95%E5%BC%B7%E5%8A%9B%E3%81%AAWeb%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E3%81%99%E3%81%B0%E3%82%84%E3%81%8F%E6%A7%8B%E7%AF%89%E3%81%99%E3%82%8B%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF-Brad-Ediger/dp/4873113865)

i18n
----

* ゴール
    * 使い方がわかる。
* 参考
    * [Rails Internationalization (I18n) API（日本語）](http://railsguides.jp/i18n.html)
    * [Rails Internationalization (I18n) API](http://guides.rubyonrails.org/i18n.html)
    * [Rails3事始め: I18n](http://rails3try.blogspot.jp/search/label/I18n)
    * [Rails 2.3.4 と I18n - Rails 雑感 - Ruby on Rails with OIAX](http://www.oiax.jp/rails/zakkan/rails_2_3_4_and_i18n.html)
        * [2009-09-18 - akimatter](http://d.hatena.ne.jp/akm/20090918)
    * [ドットインストール Ruby on Railsの基礎 Railsを日本語化しよう](http://dotinstall.com/lessons/basic_rails/6546)


プラグイン
--------

exception_notification
======================

  * ゴール
    * 使い方が分かる
    * 「エラーの監視に便利な gem , exception_notification を使ってみた」を参考に、実際にローカルでエラーメールを受け取ってみる
  * 参考
    * [exception_notification - GitHub](https://github.com/smartinez87/exception_notification)
    * [エラーの監視に便利な gem , exception_notification を使ってみた - gotagota日記](http://gotagotagoat.hatenablog.com/entry/2014/10/08/%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%AE%E7%9B%A3%E8%A6%96%E3%81%AB%E4%BE%BF%E5%88%A9%E3%81%AA_gem_%2C_exception_notification_%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%81%9F) 
        * [homebrewでopensslを入れたら、bundle installでeventmachineのエラーが発生] (http://qiita.com/tkmiya34/items/7f4f071bda4ea81aaf62)

paperclip
=========

* ゴール
    * 使い方がわかる。
* 参考
    * [thoughtbot's paperclip at master - GitHub](http://github.com/thoughtbot/paperclip)
    * [Paperclipで画像を保存 - p0t](http://docs.komagata.org/3880)
    * [RailsのファイルアップロードgemのPaperclipの使い方 - Rails Webook](http://ruby-rails.hatenadiary.com/entry/20140716/1405443484)  とりあえず触って動かしてみたい方はこれがおすすめ

Sunspot
=========

* ゴール
    * 使い方がわかる。
* 参考
    * [Sunspot: Solr-powered search for Ruby objects](http://sunspot.github.com/)
    * [Railsで検索を高速化するならこれで決まり！Sunspotで始めるSolr入門](http://techracho.bpsinc.jp/baba/2013_08_21/12787)
    * [結局、Rails 3.2 で 大量のデータを検索する場合、Sunspot な Solr が一番 いい感じ。という面白くないオチ。 | JAM☆ぱん](http://playet.jugem.jp/?eid=169)
    * [Solr をとりあえず Rails で動かしてみた - gotagota日記](http://gotagotagoat.hatenablog.com/entry/2014/10/10/Solr_%E3%82%92%E3%81%A8%E3%82%8A%E3%81%82%E3%81%88%E3%81%9A_Rails_%E3%81%A7%E5%8B%95%E3%81%8B%E3%81%97%E3%81%A6%E3%81%BF%E3%81%9F)


テスト
-----

TDD
===

* ゴール
    * TDD（テスト駆動開発）とは何か理解する。
* 参照
    * [和田卓人の“テスト駆動開発”講座](http://gihyo.jp/dev/serial/01/tdd/0001)

unittest
========

* ゴール
    # 主にrspecを使うので、最低限の概要を把握する。

rspec
=====

* ゴール
    * rspecでテストが書ける。
    * （注: 参考リンクに書いてあるコマンドは書き方が古かったりするので、テストを実行した際に出るwarningを参照して適宜書き換える）
* 参考
    * [RSpec.info: Home](http://rspec.info/)
    * [RSpec の入門とその一歩先へ - t-wada の日記](http://d.hatena.ne.jp/t-wada/20100228/p1)
      * [requireでLoadErrorが出る時](http://blog.ruedap.com/2011/05/31/ruby-require-load-path)
      * [RSpecのshouldはもう古い！新しい記法expectを使おう！](http://qiita.com/awakia/items/d880250adc8cdbe7a32f)
    * [Rubyist Magazine - スはスペックのス 【第 1 回】 RSpec の概要と、RSpec on Rails (モデル編)](http://jp.rubyist.net/magazine/?0021-Rspec)
        * [Rails 3 でやってみた --『スはスペックのス 【第 1 回】 RSpec の概要と、RSpec on Rails (モデル編)』 - 牌語備忘録 - pygo](http://d.hatena.ne.jp/CortYuming/20120526/p3)
    * [Rails Way](http://www.amazon.co.jp/Rails-Professional-Ruby-Obie-Fernandez/dp/4798116998/)
    * [RSpecでRailsのテストをしてみるテスト。 | Ginpen.com](http://ginpen.com/2012/02/14/rspec-rails/)
* 参考書籍
    * [Everyday Rails - RSpecによるRailsテスト入門](https://leanpub.com/everydayrailsrspec-jp)