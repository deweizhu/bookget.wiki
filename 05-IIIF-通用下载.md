
IIIF是一种业界标准，凡使用此标准的网站，都有提供IIIF Manifest URI 链接，日本、美国等大部分高校图书馆，均采用IIIF标准。 理论上凡是IIIF v2/v3 标准的网站，都可以使用 bookget 下载。

![IIIF](https://zhudw.cn/wiki/iiif-logo.svg)

- 一般在图书阅读正文页，IIIF图标 (见上图) 的指向链接是 IIIF Manifest URL `https://***/manifest.json`，复制URI, 粘贴到最新版 bookget 中即可下载。


#### 手动查找
1. 以法国国家图书馆为例，其它也大同小异。打开 https://gallica.bnf.fr/view3if/ga/ark:/12148/btv1b90062819
2. 点击右上角【i】图标，复制 IIIF Manifest URL `https://***/manifest.json`，如下图：
 ![](https://zhudw.cn/wiki/0029.png)
3. 粘贴到 bookget 中，按回车键开始下载。 或者使用终端运行以下命令，下载高清图。
```shell
# -d=0或flase 表示不使用拼图模式，一般情况无需添加。
# 法国图书馆是特例，它不是标准IIIF v2/v3。

bookget -d=false "https://gallica.bnf.fr/iiif/ark:/12148/btv1b90062819/manifest.json"

# 或指定 --format 参数，参考值：
# --format="full/full/0/default.jpg" 
# --format="full/max/0/default.jpg"
# --format="full/pct:100/0/default.jpg"
bookget -d=0 --format="full/full/0/native.jpg" "https://gallica.bnf.fr/iiif/ark:/12148/btv1b90062819/manifest.json"
```


