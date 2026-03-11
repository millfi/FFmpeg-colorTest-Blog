# 目的
FFmpegで画像や動画を相互に変換したときに、色変換の指定によってはユーザーが意図する正しい色変換が出来なくなってしまうことがある。失敗例と成功例の違いを整理する。現在はSDR、SDR広色域のみ調査。浮動小数点数の誤差と思われる僅かなRGB値のズレは無視し、正しい数式で変換されているかのみ注目する。実行コマンドの節で示す様に、コーデックは{PNG, JPEG} ↔ {H.264, H.265}の4通り確かめる。
# 実行コマンド
FFmpeg: 
`.\ffmpeg-n8.0.1-76-gfa4ee7ab3c-win64-lgpl-shared-8.0\bin\ffmpeg.exe`
FFprobe:
`.\ffmpeg-n8.0.1-76-gfa4ee7ab3c-win64-lgpl-shared-8.0\bin\ffprobe.exe`
`ffmpeg`や`ffmpeg.exe`は環境変数のffmpegになります。環境変数のffmpegはバイナリ配布禁止で再現性のため、ここでは`ffmpeg`と`ffmpeg.exe`は使用禁止です。
## H.264
## H.265
# test_patternの説明
``左からRGB値がfe0000、e44700、d2542eなテストパターン
# 参考文献
[toruのブログ:Full Range で動画をエンコードして問題ないか調べてみた](https://trev16.hatenablog.com/entry/2025/03/20/155546)
[toruのブログ:YCbCr変換の係数誤り検出テストパターンの作成（一部成功）](https://trev16.hatenablog.com/entry/2019/03/31/220300)
