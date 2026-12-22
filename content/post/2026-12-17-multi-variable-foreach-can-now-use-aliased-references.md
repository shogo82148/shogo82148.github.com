---
layout: post
title: "Perl 5.44.0の多変数foreachで、エイリアス化された参照が使用できるようになったので遊んでみた"
slug: multi-variable-foreach-can-now-use-aliased-references
date: 2026-12-17 23:28:00 +0900
comments: true
categories: [perl]
---

この記事は、[Perl Advent Calendar 2026](https://qiita.com/advent-calendar/2026/perl) 17日目（代打）の記事です。
16日目は[@hkoba](https://qiita.com/hkoba)で「[デバッガとコード解析を一体化してみた](https://hkoba.hatenablog.com/entry/2026/12/16/123023)」でした。

## 背景

Perl 5.44.0 から多変数foreachで、エイリアス化された参照が使用できるようになりました。

- [perldelta - perl-5.44.0](https://metacpan.org/release/LEONT/perl-5.44.0/view/pod/perldelta.pod)

こんなコードが動くようになります。

```perl
use v5.44;
use experimental qw( refaliasing declared_refs );

my %hash = (
    one => [1],
    two => [ 2, 2 ],
);

foreach my ( $key, \@items ) (%hash) {
    say "The $key array contains: @items";
}
```

```plain
The one array contains: 1
The two array contains: 2 2
```

## refaliasing についておさらい

そもそもrefaliasingについてよく知らなかったのでおさらい。
Perl 5.22から使える機能だそうです。

以下のように `\$x = \$y` と書いておくと、
`$y`に書き込んだ内容が`$x`から読み出せたり、
逆に`$x`に書き込んだ内容が`$y`から読み出せたりします。

```perl
use v5.44;
use utf8;
use experimental 'refaliasing';

my ( $x, $y );
\$x = \$y;    # refaliasing

# $y への書き込みが $x に反映される。
$y = "hello";
say "x is $x";    # x is hello

# $x への書き込みが $y に反映される。
$x = "hi";
say "y is $y";    # y is hi
```

refaliasingはスカラーだけでなく、配列やハッシュでも同様に動作します。

```perl
use v5.44;
use utf8;
use experimental 'refaliasing';

my $y = [ 1, 2 ];
\my @x = $y;    # refaliasing

# $y への書き込みが @x にも反映される
push @$y, 3;
say "x is @x";    # x is 1 2 3

# @x への書き込みが $y にも反映される
shift @x;
say "y is @$y";    # y is 2 3
```

## declared_refs についておさらい

declared_refs は `\my @x` を `my \@x` と書けるようにする機能です。
こちらはPerl 5.26から使えます。
変数宣言のリスト内の特定の項目のみバックスラッシュを使用することを可能にします。

```perl
my ($foo, \@bar, \%baz); # equivalent to:  my $foo, \my(@bar, %baz);
```

## 多変数foreachとrefaliasingとdeclared_refsを同時に使う

多変数foreachとrefaliasingとdeclared_refsを同時に使うと、最初に提示したコードになります。

```perl
use v5.44;
use experimental qw( refaliasing declared_refs );

my %hash = (
    one => [1],
    two => [ 2, 2 ],
);

foreach my ( $key, \@items ) (%hash) {
    say "The $key array contains: @items";
}
```

## indexed関数と一緒に使った場合のバグについて

YAPC::Japan 2026 の「2026年秋のPerl」で「indexed関数と一緒に使えない」という話がありました。

- [Multi-variable foreach and refalias - 2026年秋のPerl](https://speakerdeck.com/charsbar/perl-in-2026autumn?slide=54)

これについても検証してみました。以下のスクリプトをPerl 5.44.0で実行します。

```perl
use v5.44;
use experimental qw( refaliasing declared_refs );

my @array_of_hashrefs = ( { name => 'Alice' }, { name => 'Bob' } );

foreach my ( $i, \%hash ) ( indexed @array_of_hashrefs ) {
    say "The $i array contains: $hash{name}";
}
```

`$hash{name}` が `undef` になってしまいました・・・。

```plain
Use of uninitialized value in concatenation (.) or string at array-of-hashrefs.pl line 7.
The 0 array contains: 
Use of uninitialized value in concatenation (.) or string at array-of-hashrefs.pl line 7.
The 1 array contains: 
```

この問題はバグとして報告され、Perl 5.45.5で直っているようです。

- [Segfault in for loop using refaliasing, declared_refs, builtin::indexed #24999](https://github.com/Perl/perl5/issues/24999)

```bash
$ plenv install 5.45.5 -Dusedevel
$ plenv local 5.45.5
$ perl array-of-hashrefs.pl
The 0 array contains: Alice
The 1 array contains: Bob
```

## まとめ

refaliasingとdeclared_refsについておさらいをしました。
さらに多変数foreachとrefaliasingとdeclared_refsを組み合わせて遊んでみました。

[多変数foreachは安定版になりました](https://shogo82148.github.io/blog/2024/12/10/perl-iterating-over-multiple-values-is-no-longer-experimental/)が、refaliasingとdeclared_refsはまだ実験的機能の扱いです。
使用する場合は今後の仕様変更に注意してください。

---

明日18日は[@xtetsuji](https://qiita.com/xtetsuji)で「[Perl の文字列連結が `.` である理由](https://qiita.com/xtetsuji/items/d854a5d3c64b2b17b017)」です。お楽しみに！

## 参考

- [perldelta - perl-5.44.0](https://metacpan.org/release/LEONT/perl-5.44.0/view/pod/perldelta.pod)
- [Assigning to References - perlref - perl-5.44.0](https://metacpan.org/release/LEONT/perl-5.44.0/view/pod/perlref.pod#Assigning-to-References)
- [Declaring a Reference to a Variable - perlref - perl-5.44.0](https://metacpan.org/release/LEONT/perl-5.44.0/view/pod/perlref.pod#Declaring-a-Reference-to-a-Variable)
- [Multi-variable foreach and refalias - 2026年秋のPerl](https://speakerdeck.com/charsbar/perl-in-2026autumn?slide=54)
- [Segfault in for loop using refaliasing, declared_refs, builtin::indexed #24999](https://github.com/Perl/perl5/issues/24999)
- [Perl 5.40からiterating over multiple values at a time機能が安定版になりました](https://shogo82148.github.io/blog/2024/12/10/perl-iterating-over-multiple-values-is-no-longer-experimental/)
