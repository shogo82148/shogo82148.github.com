---
layout: post
title: "Perl製のExifToolをGo言語から使う"
slug: use-exiftool-from-golang
date: 2026-12-21 23:28:00 +0900
comments: true
categories: [perl, go, golang]
---

この記事は、[Perl Advent Calendar 2026](https://qiita.com/advent-calendar/2026/perl) 21日目（穴埋め）の記事です。20日目は[@songmu](https://qiita.com/songmu)で「[MinillaをGitHub Actions上で動かせるようになりました](https://songmu.jp/riji/entry/2026-12-18-minilla-on-github-actions.html)」でした。

## 背景・目的

今年の7月に[goccy/go-perl](https://github.com/goccy/go-perl)なるプロダクトが公開されました。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Pure Go で動く SpiderMonkey / Python / Perl です。
ご査収ください #golang

- https://t.co/auSyWcRpWN
- https://t.co/b3JXNCDkMx
- https://t.co/4G7jTTgiwd</p>&mdash; Masaaki Goshima (@goccy54) <a href="https://x.com/goccy54/status/2075859611798925620?ref_src=twsrc%5Etfw">July 11, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

PerlをWASMにコンパイルし、それをさらにGoのコードにトランスパイルするという、脅威のプロダクトです。
原理的に可能なのはわかります。しかしそれを実現するところまでやるのがすごい・・・。

これはなにか面白そうだぞ、ということでなにか動かしてみることにしました。
そこそこの規模でGo言語から使えると嬉しそうなプロダクト、と少し考えて思いついたのが[ExifTool](https://exiftool.org/)です。
以前のブログ記事でも紹介しましたが、ExifTool実はPerl製なんですね。

- [ExifToolがすごいという話](https://shogo82148.github.io/blog/2023/12/11/2023-12-11-introduce-exiftool/)

`go-perl`はCPANモジュールのテスト通過率も公開しています。
このページに[Image::ExifTool](https://metacpan.org/pod/Image::ExifTool)も載っていて、なんとテストをすべてパスしています！

- [go-perl CPAN Reports](https://goccy.github.io/go-perl-cpan-reports/)
- [Image-ExifTool - go-perl CPAN Reports](https://goccy.github.io/go-perl-cpan-reports/d/Image-ExifTool)

なんかできる気がしてきた！

## 実際に動かしてみる

というわけで（Claude Code先生が）作ったのがこれです。

- [shogo82148/go-exiftool v0.1.0](https://github.com/shogo82148/go-exiftool/releases/tag/v0.1.0)

試しに[今年もアドベントカレンダー（物理）買いました](https://shogo82148.github.io/blog/2023/12/06/2023-12-06-advent-calendar/)で撮影した写真を読み込ませてみましょう。

```go
package main

import (
	"fmt"
	"log"

	exiftool "github.com/shogo82148/go-exiftool"
)

func main() {
	et, err := exiftool.New()
	if err != nil {
		log.Fatal(err)
	}
	defer et.Close()

	f, err := et.Extract("2023-12-06-advent-calendar1.jpeg")
	if err != nil {
		log.Fatal(err)
	}

	for _, t := range f.Tags {
		fmt.Printf("%-15s %-30s %v\n", t.Group, t.Name, t.Print)
	}
}
```

iPhone 15 Proで撮影したこと、2023年12月5日に撮影したこと等が読み取れていますね！

```plain
JFIF            YResolution                    72
File            YCbCrSubSampling               YCbCr4:2:0 (2 2)
File            FileTypeExtension              jpg
Apple           PhotosAppFeatureFlags          1
File            ExifByteOrder                  Big-endian (Motorola, MM)
ExifIFD         BrightnessValue                4.372311574
Composite       FocalLength35efl               6.9 mm (35 mm equivalent: 48.0 mm)
Apple           AccelerationVector             -0.9842818985 0.005856786394 -0.1576361208
XMP-exif        CompositeImage                 2
Apple           AFPerformance                  66 1 37
ExifIFD         SubSecTimeDigitized            118
System          FileSize                       191 kB
Composite       LensID                         iPhone 15 Pro back triple camera 6.86mm f/1.78
ExifIFD         FNumber                        1.8
ExifIFD         FocalLengthIn35mmFormat        48 mm
ExifTool        ExifToolVersion                13.71
File            ImageHeight                    768
System          FileAccessDate                 2026:12:24 14:34:58+00:00
ExifIFD         ColorSpace                     sRGB
Apple           AETarget                       195
ExifIFD         ApertureValue                  1.8
XMP-x           XMPToolkit                     XMP Core 6.0.0
Apple           PhotoIdentifier                ED3BCC04-CBFA-419A-82CE-A48A049C3755
ExifIFD         DateTimeOriginal               2023:12:05 12:55:27
Apple           AFMeasuredDepth                63
ExifIFD         ExifImageHeight                768
ExifIFD         MeteringMode                   Spot
Composite       ShutterSpeed                   1/120
Apple           RunTimeFlags                   Valid
ExifIFD         SubSecTime                     118
IPTC            ApplicationRecordVersion       2
ExifIFD         SensingMethod                  One-chip color area
Composite       DateTimeCreated                2023:12:05 12:55:27+09:00
ExifIFD         OffsetTimeOriginal             +09:00
Composite       FOV                            41.1 deg
Apple           CameraType                     Back Normal
ExifIFD         OffsetTimeDigitized            +09:00
IFD0            YResolution                    72
ExifIFD         CreateDate                     2023:12:05 12:55:27
Apple           RunTimeScale                   1000000000
ExifIFD         LensInfo                       2.220000029-9mm f/1.779999971-2.8
Composite       Aperture                       1.8
Composite       CircleOfConfusion              0.004 mm
ExifIFD         LensModel                      iPhone 15 Pro back triple camera 6.86mm f/1.78
ExifIFD         SceneType                      Directly photographed
ExifIFD         OffsetTime                     +09:00
File            ColorComponents                3
Composite       SubSecDateTimeOriginal         2023:12:05 12:55:27.118+09:00
ExifIFD         CompositeImage                 General Composite Image
Apple           HDRHeadroom                    1.00999999
Apple           MakerNoteVersion               14
ExifIFD         SubSecTimeOriginal             118
IPTC            CodedCharacterSet              UTF8
Composite       LightValue                     8.6
File            BitsPerSample                  8
XMP-dc          Subject                        
ExifIFD         ExposureMode                   Auto
ExifIFD         ExposureTime                   1/120
IPTC            DigitalCreationDate            2023:12:05
System          FileModifyDate                 2026:12:24 14:34:58+00:00
Composite       Megapixels                     0.786
ExifIFD         ExposureCompensation           0
Apple           ImageCaptureType               Scene
File            EncodingProcess                Baseline DCT, Huffman coding
Composite       ImageSize                      1024x768
Composite       SubSecCreateDate               2023:12:05 12:55:27.118+09:00
ExifIFD         ShutterSpeedValue              1/120
ExifIFD         FocalLength                    6.9 mm
IPTC            DigitalCreationTime            12:55:27
ExifIFD         ExifImageWidth                 1024
JFIF            JFIFVersion                    1.01
Apple           RunTimeValue                   144330610059958
ExifIFD         WhiteBalance                   Auto
ExifIFD         SubjectArea                    2349 1553 371 374
ExifIFD         Flash                          Off, Did not fire
IPTC            TimeCreated                    12:55:27+09:00
IFD0            XResolution                    72
Apple           AFConfidence                   100
File            MIMEType                       image/jpeg
ExifIFD         ISO                            100
IFD0            ResolutionUnit                 inches
ExifIFD         ExposureProgram                Program AE
IFD0            PhotometricInterpretation      RGB
File            ImageWidth                     1024
Composite       DOF                            
Apple           SignalToNoiseRatio             40.86616897
XMP-photoshop   DateCreated                    2023:12:05 12:55:27.118+09:00
System          Directory                      /Users/shogo/tmp/2026-12-24-exiftool
Apple           AEStable                       Yes
Apple           HDRGain                        0.008332318627
Apple           AEAverage                      198
ExifIFD         ExifVersion                    0232
Composite       DigitalCreationDateTime        2023:12:05 12:55:27
JFIF            ResolutionUnit                 None
Composite       RunTimeSincePowerUp            1 days 16:05:31
Composite       HyperfocalDistance             6.16 m
Apple           RunTimeEpoch                   0
Photoshop       IPTCDigest                     0cbad6beaba2add1db62fe4a588c88b0
Apple           SemanticStyle                  {_0=1,_1=0,_2=0,_3=0}
Apple           AFStable                       Yes
Apple           FocusDistanceRange             0.55 - 0.82 m
XMP-xmp         CreateDate                     2023:12:05 12:55:27.118
Apple           SemanticStylePreset            
System          FileInodeChangeDate            2026:12:24 14:34:58+00:00
Apple           FocusPosition                  98
ExifIFD         LensMake                       Apple
IFD0            Orientation                    Horizontal (normal)
Apple           ColorTemperature               3632
File            FileType                       JPEG
JFIF            XResolution                    72
ExifIFD         CustomRendered                 Normal
Composite       ScaleFactor35efl               7.0
Apple           LuminanceNoiseAmplitude        0.01099999994
File            CurrentIPTCDigest              0cbad6beaba2add1db62fe4a588c88b0
IPTC            DateCreated                    2023:12:05
System          FilePermissions                -rw-r--r--
Apple           SemanticStyleRenderingVer      
System          FileName                       2023-12-06-advent-calendar1.jpeg
```

## まとめ

[goccy/go-perl](https://github.com/goccy/go-perl)を使って[ExifTool](https://exiftool.org/)をGo言語上で動かしてみました。

- [shogo82148/go-exiftool v0.1.0](https://github.com/shogo82148/go-exiftool/releases/tag/v0.1.0)

非常に互換性が高く、ExifToolという大きめのプロダクトでも難なく動くことが確認できました。
Exifを解析したくなったときにぜひご利用ください！

---

明日22日はTBDで「TBD」です。お楽しみに！

## 参考

- [goccy/go-perl](https://github.com/goccy/go-perl)
- [ExifTool](https://exiftool.org/)
- [ExifToolがすごいという話](https://shogo82148.github.io/blog/2023/12/11/2023-12-11-introduce-exiftool/)
- [go-perl CPAN Reports](https://goccy.github.io/go-perl-cpan-reports/)
- [Image-ExifTool - go-perl CPAN Reports](https://goccy.github.io/go-perl-cpan-reports/d/Image-ExifTool)
- [shogo82148/go-exiftool v0.1.0](https://github.com/shogo82148/go-exiftool/releases/tag/v0.1.0)
