---
layout: post
title: "Go言語のmath.J1のバグを修正した"
slug: fix-math-j1-of-go
date: 2026-11-18 21:25:00 +0900
comments: true
categories: [go, golang]
---

Goにコントリビュートしたぞ！

- [847626: math: fix sign of J1 for small negative arguments](https://go-review.googlesource.com/c/go/+/847626)

## 背景

Goで浮動小数点数演算を行うライブラリーを書いています。

- [Go言語で半精度浮動小数点数や四倍精度浮動小数点数などを扱うモジュールを書いた](https://shogo82148.github.io/blog/2026/10/09/golang-multi-precision-floats/)

このライブラリーに[math package](https://pkg.go.dev/math)相当の機能を実装していたのですが、`math.J1`（第一種ベッセル関数）の結果が合わない。
（Claude Code先生の）調査の結果、どうやらGoの標準パッケージの実装が間違っていることがわかったのです。

## バグの内容

`J1` は奇関数なので `J1(-x) = -J1(x)` を満たすべきです。
ところが実際に試してみるとそうはなりません。

- [math: J1 returns the wrong sign for small negative arguments #82101](https://github.com/golang/go/issues/82101)

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	// J1 は奇関数なので J1(-x) = -J1(x) であるべき。
	for _, x := range []float64{1e-30, 1e-9, 1e-4} {
		fmt.Printf("J1(%g) = %g, J1(%g) = %g\n", x, math.J1(x), -x, math.J1(-x))
	}
	// Jn(1, x) と Jn(-1, x) も同じコードを使っている。
	fmt.Printf("Jn(1, -1e-30) = %g\n", math.Jn(1, -1e-30))
	fmt.Printf("Jn(-1, 1e-30) = %g\n", math.Jn(-1, 1e-30))
}
```

Go 1.27.2 での実行結果：

```plain
J1(1e-30) = 5e-31, J1(-1e-30) = 5e-31
J1(1e-09) = 5e-10, J1(-1e-09) = 5e-10
J1(0.0001) = 4.99999999375e-05, J1(-0.0001) = -4.99999999375e-05
Jn(1, -1e-30) = 5e-31
Jn(-1, 1e-30) = 5e-31
```

小さい `x` に対して `J1(-x) = J1(x)` になってしまいます。

## 修正内容

修正はテストを除けは3行だけです。

- [Commit 4d188ce](https://github.com/golang/go/commit/4d188ce6a41467bf4c4de0b830aa837dc33cbb68)

```diff
diff --git a/src/math/all_test.go b/src/math/all_test.go
index 143f00e10ed2a9..7b4b5a8d13e797 100644
--- a/src/math/all_test.go
+++ b/src/math/all_test.go
@@ -2825,6 +2825,19 @@ func TestJ1(t *testing.T) {
 			t.Errorf("J1(%g) = %g, want %g", vfj0SC[i], f, j1SC[i])
 		}
 	}
+
+	// https://go.dev/issue/82101
+	for _, x := range []float64{SmallestNonzeroFloat64, 1e-30, 1e-9, 1.0 / (1 << 27), 1e-4, 1, 2.5, 1e10} {
+		if f, g := J1(-x), -J1(x); !alike(f, g) {
+			t.Errorf("J1(%g) = %g, want %g", -x, f, g)
+		}
+		if f, g := Jn(1, -x), -J1(x); !alike(f, g) {
+			t.Errorf("Jn(1, %g) = %g, want %g", -x, f, g)
+		}
+		if f, g := Jn(-1, x), -J1(x); !alike(f, g) {
+			t.Errorf("Jn(-1, %g) = %g, want %g", x, f, g)
+		}
+	}
 }
 
 func TestJn(t *testing.T) {
diff --git a/src/math/j1.go b/src/math/j1.go
index cc19e75b95002a..7a30b4d9731232 100644
--- a/src/math/j1.go
+++ b/src/math/j1.go
@@ -132,6 +132,9 @@ func J1(x float64) float64 {
 		return z
 	}
 	if x < TwoM27 { // |x|<2**-27
+		if sign {
+			return -0.5 * x
+		}
 		return 0.5 * x // inexact if x!=0 necessary
 	}
 	z := x * x
```

`J1` 関数は `x` が負の場合、正の数に正規化してから処理を行い、最後に符号を元に戻す、という処理の流れになっています。
`|x|<2**-27` の場合だけ「最後に符号を元に戻す」処理が抜けていたので、間違った結果が返っていたのでした。

2026-12-03現在の `master` ブランチで先ほどの再現プログラムを実行すると、直っていることが確認できます。

[go1.28-devel_74f57fa2f](https://github.com/golang/go/tree/74f57fa2fc09dd419c7ec6e907f212c09de5edbf) での実行結果：

```plain
J1(1e-30) = 5e-31, J1(-1e-30) = -5e-31
J1(1e-09) = 5e-10, J1(-1e-09) = -5e-10
J1(0.0001) = 4.99999999375e-05, J1(-0.0001) = -4.99999999375e-05
Jn(1, -1e-30) = -5e-31
Jn(-1, 1e-30) = -5e-31
```

## まとめ

Go言語の標準パッケージの `math.J1`（第一種ベッセル関数）にあったバグを修正しました。
何事もなければ、来年2月のGo 1.28に取り込まれるはずです。

`math.J1` はGo 1からあるとても古い関数です。そんな関数にもまだバグが潜んでいるとは・・・。

## 参考

- [Go言語で半精度浮動小数点数や四倍精度浮動小数点数などを扱うモジュールを書いた](https://shogo82148.github.io/blog/2026/10/09/golang-multi-precision-floats/)
- [math: J1 returns the wrong sign for small negative arguments #82101](https://github.com/golang/go/issues/82101)
- [847626: math: fix sign of J1 for small negative arguments](https://go-review.googlesource.com/c/go/+/847626)
- [Commit 4d188ce](https://github.com/golang/go/commit/4d188ce6a41467bf4c4de0b830aa837dc33cbb68)
