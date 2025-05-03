
IIIF是一种业界标准，凡使用此标准的网站，都有提供IIIF Manifest 链接，如哈佛大学、牛津大学等图书馆。适用性更广，理论上所有支持IIIF的图书馆都可以下载。
#### 手动查找
1. 以法国国家图书馆为例，其它也大同小异。打开 https://gallica.bnf.fr/view3if/ga/ark:/12148/btv1b90062819
2. 点击右上角【i】图标，复制 IIIF MANIFEST 网址，如下图：
 ![](https://zhudw.cn/wiki/0029.png)
3. 粘贴到 bookget 中，按回车键开始下载。 或者使用终端运行以下命令，下载高清图。
```shell
# -threads=1 是单线程，会慢一点儿，可以省略。但是法国图书馆有限制连接数，会更友好一些。
bookget -dezoomify-rs -threads=1 "https://gallica.bnf.fr/iiif/ark:/12148/btv1b90062819/manifest.json"
```

#### 自动检测
复制包含IIIF Manifest链接的网页URL，或者直接复制IIIF Manifest的URL，
粘贴到urls.txt中保存，运行bookget即可自动检测识别。

如果检测成功，你会看到类似以下内容的提示。
```
2022/03/27 08:00:54 Auto Detect 0001  https://dcollections.lib.keio.ac.jp/ja/kanseki/110x-24-1
2022/03/27 08:00:55 Get 0001  https://dcollections.lib.keio.ac.jp/sites/default/files/iiif/KAN/110X-24-1/manifest.json
2022/03/27 08:00:56  46 pages.
2022/03/27 08:00:56 save as  D:\src\bookget\Downloads\book.110X-24-1\dezoomify-rs.urls.bat  (5.38 KB)
2022/03/27 08:00:56 Get 0001  https://iiif.lib.keio.ac.jp/iipsrv/KAN/110X-24-1/tif/001.tif/full/full/0/default.jpg
```

附：已通过测试的URL如下
第一种：IIIF Manifest 的URL（推荐手动找URL）
```
https://iiif.lib.harvard.edu/manifests/drs:53262215
https://digicoll.lib.berkeley.edu/nanna/iiif/91514/manifest
https://khirin-a.rekihaku.ac.jp/iiif/rekihaku/H-173-1/manifest.json
https://khirin-a.rekihaku.ac.jp/manifests/sohan_shiki/H-172-01.json
https://dcollections.lib.keio.ac.jp/sites/default/files/iiif/KAN/110X-24-1/manifest.json
https://iiif.bodleian.ox.ac.uk/iiif/manifest/310cb04e-6bce-44e3-85b5-03417c9644a8.json
https://api.digitale-sammlungen.de/iiif/presentation/v2/bsb11129280/manifest
https://figgy.princeton.edu/concern/scanned_resources/e5313f5e-f2fc-4bdd-a894-7cffac271dfd/manifest
https://eap.bl.uk/archive-file/EAP012-1-1-1/manifest
```
第二种：包含IIIF Manifest链接的网页URL
```
https://dcollections.lib.keio.ac.jp/ja/kanseki/110x-24-1  
https://khirin-a.rekihaku.ac.jp/sohanshiki/h-172-1
https://khirin-a.rekihaku.ac.jp/sohankanjo/h-173-1 
```

