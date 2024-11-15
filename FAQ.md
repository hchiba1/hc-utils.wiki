* `rscript`の中の`convert`でエラーが出る
```
convert-im6.q16: attempt to perform an operation not allowed by the security policy `PDF' @ error/constitute.c/IsCoderAuthorized/421.
convert-im6.q16: no images defined `Rplots.png' @ error/convert.c/ConvertImageCommand/3229.
```
セキュリティポリシーを変更する
```
$ sudo vi /etc/ImageMagick-6/policy.xml
  <policy domain="coder" rights="none" pattern="PDF" />
```
↓
```
  <policy domain="coder" rights="read|write" pattern="PDF" />
```