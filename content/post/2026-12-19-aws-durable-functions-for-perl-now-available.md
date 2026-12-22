---
layout: post
title: "PerlでもAWS Durable Functionsが利用可能になりました"
slug: aws-durable-functions-for-perl-now-available
date: 2026-12-19 23:28:00 +0900
comments: true
categories: [perl]
---

この記事は、[Perl Advent Calendar 2026](https://qiita.com/advent-calendar/2026/perl) 19日目（代打）の記事です。
18日目は[@xtetsuji](https://qiita.com/xtetsuji)で「[Perl の文字列連結が `.` である理由](https://qiita.com/xtetsuji/items/d854a5d3c64b2b17b017)」でした。

## 背景

去年の12月にAWS Lambda Durable Functionsが発表されました。

- [AWS Lambda Durable Functions を使用して複数ステップのアプリケーションと AI ワークフローを構築](https://aws.amazon.com/jp/blogs/news/build-multi-step-applications-and-ai-workflows-with-aws-lambda-durable-functions/)

対応言語はTypeScript/JavaScriptとPythonです。
僕はどちらの言語もメインでは使っていないので、様子見してました。

その後、今年の10月から11月にかけてGoとRustがサポートされました。やったGoなら僕でも使えるぞ！

- [AWS Lambda Durable Execution SDK for Go の一般提供を開始](https://aws.amazon.com/jp/about-aws/whats-new/2026/10/aws-lambda-durable-go-sdk-support/)
- [AWS Lambda Durable Execution SDK for Rust is now generally available](https://aws.amazon.com/jp/about-aws/whats-new/2026/11/lambda-durable-execution-sdk-rust/)

ここでふとあることに気が付きました。
GoもRustも任意のプログラミング言語をAWS Lambda上で実行するための仕組みである「カスタムランタイム」を使っています。
僕は以前[カスタムランタイムでPerlを実行したこと](https://shogo82148.github.io/blog/2018/12/16/run-cgi-in-aws-lambda/)があります。
AWS Lambda Durable Functionsがカスタムランタイムで動くなら、**Perlでも動くのでは？？？**

ここでAWS Lambda Durable Functionsがリリースされたときの告知ブログを改めて読み直してみましょう。

> **任意のプログラミング言語**でシーケンシャルコードを記述すれば、Durable Functionsが進行状況を追跡し、障害発生時に自動的に再試行し、定義された時点で最大 1 年間実行を一時停止します。
>
> (強調は筆者)
>
> [AWS Lambda Durable Functions を使用して複数ステップのアプリケーションと AI ワークフローを構築](https://aws.amazon.com/jp/blogs/news/build-multi-step-applications-and-ai-workflows-with-aws-lambda-durable-functions/)

**任意のプログラミング言語って書いてあるじゃん！！**

そう、AWS Lambda Durable Functionsは最初から任意のプログラミング言語で動くよう設計された機能だったのです。
僕はてっきりNode.jsやPythonのランタイムに魔改造が施してあって、TypeScript/JavaScriptとPythonでしか動かないものだと勘違いしていました。

## 動かしてみる

というわけでAWS Lambda Durable FunctionsをPerlで動かしてみました。
少し前はニンゲンがAPIの仕様を調査・理解してニンゲンの手でSDKを実装する必要がありました。しかし今はAIがあります。
他言語のSDKの実装はすでに存在するので、Claude Code先生に「Perlに移植して」と頼んだら30分で動くものを作ってくれました。
いい時代になったものです。

- [shogo82148/p5-aws-lambda-durable-execution](https://github.com/shogo82148/p5-aws-lambda-durable-execution)
- [AWS::Lambda::DurableExecution](https://metacpan.org/pod/AWS::Lambda::DurableExecution)

以下、SDKを使うスクリプトの例です。

```perl
# handler.pl
use utf8;
use warnings;
use strict;
use lib "$ENV{LAMBDA_TASK_ROOT}/extlocal/lib/perl5";
use AWS::Lambda::DurableExecution;

# ハンドラーを「handler.handle」に設定し、関数の永続実行設定を有効にしてください。
my $workflow = durable_execution(sub {
    my ($event, $ctx) = @_;

    # ステップはその結果をチェックポイントに保存します。リプレイ時には再実行されません。
    my $greeting = $ctx->step('greet', sub {
        my $step = shift;
        return "hello " . ($event->{name} // 'world');
    });

    # 演算処理時間を消費せずに10秒間実行を一時停止します。
    $ctx->wait('pause', 10);

    # 子コンテキストで項目を1つずつ処理します。
    # 今のところ並列実行はできません。すべて直列に処理されます。
    my $batch = $ctx->map('lengths', [qw(foo barbaz)], sub {
        my ($child, $item) = @_;
        return $child->step(sub { length $item });
    });
    $batch->throw_if_error;

    return {
        greeting => $greeting,
        lengths  => [ $batch->get_results ],
    };
});

sub handle { $workflow->(@_) }

1;
```

この関数を以下の設定でデプロイすれば動きます。

- ランタイム: `provided.al2023`
- ハンドラー: `handler.handle`
- レイヤー: `arn:aws:lambda:ap-northeast-1:445285296882:layer:perl-5-44-runtime-al2023-arm64:4`
- 永続実行: 有効（関数の作成時にしか設定できないので注意）
- CPUアーキテクチャー: `arm64`

cpanfile, Makefile等を含む完全な例は以下にあります。

- [examples/durable](https://github.com/shogo82148/p5-aws-lambda-durable-execution/tree/f3b0da40f30663cc6266eae91ff7990daf5f0d9d10b854df716fed79def45479/examples/durable)

## まとめ

PerlでAWS Lambda Durable Functionsを動かしてみました。

- [shogo82148/p5-aws-lambda-durable-execution](https://github.com/shogo82148/p5-aws-lambda-durable-execution)
- [AWS::Lambda::DurableExecution](https://metacpan.org/pod/AWS::Lambda::DurableExecution)

多分きっと便利だと思うので、ぜひ使ってみてください！
（僕はもうPerlメインでは書いてないので・・・誰か・・・）

---

明日20日は[@songmu](https://qiita.com/songmu)で「[MinillaをGitHub Actions上で動かせるようになりました](https://songmu.jp/riji/entry/2026-12-18-minilla-on-github-actions.html)」です。お楽しみに！

## 参考

- [AWS Lambda Durable Functions を使用して複数ステップのアプリケーションと AI ワークフローを構築](https://aws.amazon.com/jp/blogs/news/build-multi-step-applications-and-ai-workflows-with-aws-lambda-durable-functions/)
- [AWS Lambda Durable Execution SDK for Go の一般提供を開始](https://aws.amazon.com/jp/about-aws/whats-new/2026/10/aws-lambda-durable-go-sdk-support/)
- [AWS Lambda Durable Execution SDK for Rust is now generally available](https://aws.amazon.com/jp/about-aws/whats-new/2026/11/lambda-durable-execution-sdk-rust/)
- [AWS LambdaでCGIを蘇らせる](https://shogo82148.github.io/blog/2018/12/16/run-cgi-in-aws-lambda/)
- [shogo82148/p5-aws-lambda-durable-execution](https://github.com/shogo82148/p5-aws-lambda-durable-execution)
- [AWS::Lambda::DurableExecution](https://metacpan.org/pod/AWS::Lambda::DurableExecution)
