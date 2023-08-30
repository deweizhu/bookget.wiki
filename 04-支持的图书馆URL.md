bookget 不是无所不能，它目前仅支持约50+个数字图书馆。每个图书馆的下载地址不同，请仔细阅读下文。

### 中国地区数字图书馆：
1. [中国][国家图书馆](http://read.nlc.cn/thematDataSearch/toGujiIndex)
```
多册：http://read.nlc.cn/allSearch/searchDetail?searchType=1002&showType=1&indexName=data_892&fid=411999021002
单册：http://read.nlc.cn/OutOpenBook/OpenObjectBook?aid=892&bid=96323.0

单图：http://read.nlc.cn/OutOpenBook/OpenObjectPic?aid=418&bid=66754.0&lid=4103290189_0189&did=4103290189
多图：http://read.nlc.cn/allSearch/searchDetail?searchType=all&showType=1&indexName=data_1080&fid=00N000846

对照阅读，影像和矢量：
http://read.nlc.cn/OutOpenBook/OpenTwoObjectBook?aid=403&bid=70497.0&cid=125156
http://read.nlc.cn/allSearch/searchDetail?searchType=12&showType=1&indexName=data_403&fid=312001060125
```

2. [中国][香港中文大学图书馆](https://repository.lib.cuhk.edu.hk/sc/collection)
```
https://repository.lib.cuhk.edu.hk/sc/item/cuhk-412225#page/1/mode/2up
```

3. [中国][香港科技大学图书馆](https://lbezone.hkust.edu.hk/rse/?s=*&sort=pubyear&order=asc&scopename=chinese-collection)
```
https://lbezone.hkust.edu.hk/bib/b1129168
```

4. [中国][台北古籍与特藏文献](https://rbook.ncl.edu.tw/NCLSearch)   
* 提示：該網站有封禁IP的功能，大約下載100多頁的時候，會被禁止IP（此時無法用瀏覽器閱讀書影）。
* 方法一：在被封IP後，更換新IP，可繼續下載。
* 方法二：使用bookget -speed=5 延時5秒，或許可以延長下載時間。
```
https://rbook.ncl.edu.tw/NCLSearch/Search/SearchDetail?item=422a7598bd0046aebf2684ae0f945d25fDcyODIz0&image=1&page=&whereString=&sourceWhereString=&SourceID=

bookget -speed=5 "https://rbook.ncl.edu.tw/NCLSearch/Search/SearchDetail?item=422a7598bd0046aebf2684ae0f945d25fDcyODIz0&image=1&page=&whereString=&sourceWhereString=&SourceID="
```

5. [中国][台北故宫博物院 – 善本古籍 ](https://rbk-doc.npm.edu.tw/)   
   注：查阅相关Wiki [10 台北故宫博物院 善本古籍](https://github.com/deweizhu/bookget/wiki/10-%E5%8F%B0%E5%8C%97%E6%95%85%E5%AE%AB%E5%8D%9A%E7%89%A9%E9%99%A2-%E5%96%84%E6%9C%AC%E5%8F%A4%E7%B1%8D)

6. [中国][四川古籍数字图书馆](http://guji.sclib.org/qt-zxsk.html)   
```
http://guji.sclib.org/qt-tsxq.html?id=52
http://guji.sclib.org/viewer.html?bookId=52#page=18&viewer=picture
```

7. [中国][云南古籍数字图书馆](http://msq.ynlib.cn/)   
```
http://msq.ynlib.cn/#/details/?id=1001
http://msq.ynlib.cn/frontend/viewer.html?typeId=80&bookId=1001#/page=1&viewer=picture
http://msq.ynlib.cn/frontend/viewer.html?typeId=80&bookId=29010654-0001#/page=2&viewer=picture
```

8. [中国][天一阁博物院古籍数字图书馆](https://gj.tianyige.com.cn/)

```
https://gj.tianyige.com.cn/SearchPage/c56c5afbb95f667c96c57b6d3b4c5f0c
https://gj.tianyige.com.cn/Book?catalogId=c56c5afbb95f667c96c57b6d3b4c5f0c&directoryId=5adf0ab25f361ec4c96205023079c8b9&fascicleId=c3e3ee09cfbb2059c586207344310943
```

9. [中国][广州大典](http://gzdd.gzlib.gov.cn/Hrcanton/)   
   注：可通过微信小程序【粤通读】注册读者证。  
```
http://gzdd.gzlib.gov.cn/Hrcanton/Search/ResultDetail?BookId=GZDD022601004
http://gzdd.gzlib.gov.cn/Hrcanton/Search/ResultSummary?bookid=GZDD022601004&filename=GZDD022601004#
```

10. [中国][深圳市古籍数字图书馆](https://yun.szlib.org.cn/stgj2021/)
```
https://yun.szlib.org.cn/stgj2021/srchshowbook?type=4&book_id=18269  
https://yun.szlib.org.cn/stgj2021/srchshowbook?type=1&book_id=18017
```

11. [中国][洛阳市图书馆](http://111.7.82.29:8090/index.php)
```
http://111.7.82.29:8090/productshow.php?cid=4&id=112
```

12. [中国][温州市图书馆-瓯越记忆](https://oyjy.wzlib.cn/pdf/)
```
https://oyjy.wzlib.cn/resource/?id=61e4c764505415b2e6921e5e
https://oyjy.wzlib.cn/resource/?id=62c56bb357de1ef36b1f5614
```
13. ~~[中国][江苏省珍贵古籍数字平台](http://218.2.105.121/)(已失效)~~   
```
http://218.2.105.121/#/details?id=0000113BY03-0001
```
14. [中国][北京故宫博物院-故宫名画记](https://minghuaji.dpm.org.cn/)
```
https://minghuaji.dpm.org.cn/paint/appreciate?id=5smofke1r2qxhsolfpvrzadlyhsvpr7s
https://m-minghuaji.dpm.org.cn/paint/appreciate?id=b0a15b3767a5c12089ec45563741112b
```

15. [中国][中华寻根网（国图）](http://ouroots.nlc.cn/genealogyCulture.html)
```
http://ouroots.nlc.cn/view.html?41510488-2-1-1-%E8%95%AD%E5%B1%B1%E6%B9%98%E5%8D%97%E9%9F%93%E6%B0%8F%E5%AE%B6%E8%AD%9C-SZJP00001
```
16. [中国][国家哲学社会科学文献中心-古籍](https://www.ncpssd.org/Literature/ancientbooklist?nav=5)   

```
https://www.ncpssd.org/Literature/fullTextRead?filePath=https%3A%2F%2Fft.ncpssd.org%2Fpdf%2Fgetn%2Fancient%2Fpdf%2F70017386.pdf
```
17. [中国][云南中医药大学古籍数字图书馆](http://guji.ynutcm.edu.cn/Yngj/Home/Index)
```
http://guji.ynutcm.edu.cn/Yngj/Data/Detail?id=7032
```
18. [中国][云南数字方志馆](http://dfz.yn.gov.cn/record/home)
```
http://dfz.yn.gov.cn/record/pdf?id=old060001
```
19. [中国][香港大学数字图书馆](https://digitalrepository.lib.hku.hk/)
```
https://digitalrepository.lib.hku.hk/catalog/1c18md13n
https://digitalrepository.lib.hku.hk/catalog/8k71v868x
```
20. [中国][苏州博物馆-古籍](https://www.szmuseum.com/Ancient/BookList/zggj)
```
https://www.szmuseum.com/Ancient/BookDetails/06a92a0c-498f-4d34-8b91-9d88cd801bfc
```

### 欧美数字图书馆：
1. [美国][哈佛大学图书馆](https://hollis.harvard.edu/) [或哈佛燕京图书馆藏](https://gj.library.sh.cn/org/harvard)   
```
https://iiif.lib.harvard.edu/manifests/view/drs:53262215
```

2. [美国][hathitrust数字图书馆](https://www.hathitrust.org/)
```
https://babel.hathitrust.org/cgi/pt?id=uc1.c087423515
```

3. [美国][普林斯顿大学图书馆](https://library.princeton.edu/)
```
https://catalog.princeton.edu/catalog/9940468523506421
https://dpul.princeton.edu/catalog/99915a8b423b596e47540e3feeee19b8
```

4. [美国][国会图书馆](https://www.loc.gov/collections/chinese-rare-books/)   
   注：最佳方案是使用海外VPN，也有其它方法，在此不作讨论。
```
https://www.loc.gov/item/2014514163/
```

5. [美国][斯坦福大学图书馆](https://searchworks.stanford.edu/?f%5Baccess_facet%5D%5B%5D=Online&f%5Bbuilding_facet%5D%5B%5D=East+Asia&f%5Bformat_main_ssim%5D%5B%5D=Book&f%5Blanguage%5D%5B%5D=Chinese&utf8=%E2%9C%93)
```
https://searchworks.stanford.edu/view/4182111   
```

6. [德国][柏林国立图书馆](https://digital.staatsbibliothek-berlin.de)
```
https://digital.staatsbibliothek-berlin.de/werkansicht?PPN=PPN3343671770
https://digital.staatsbibliothek-berlin.de/werkansicht?PPN=PPN3343671770&PHYSID=PHYS_0001
```

7. [德国][巴伐利亚州立图书馆](https://ostasien.digitale-sammlungen.de/)或[www.digitale-sammlungen.de](https://www.digitale-sammlungen.de/)   
```
https://ostasien.digitale-sammlungen.de/view/bsb11129280/1
https://www.digitale-sammlungen.de/en/view/bsb11129280?page=,1
```
8. [英国][牛津大学博德利图书馆](https://digital.bodleian.ox.ac.uk/collections/chinese-digitization-project/)
```
https://digital.bodleian.ox.ac.uk/objects/310cb04e-6bce-44e3-85b5-03417c9644a8/
```
9. [英国][大英图书馆（手稿本）](http://www.bl.uk/manuscripts/)
```
http://www.bl.uk/manuscripts/Viewer.aspx?ref=or_6814!1_fs001r
```
10. ~~[美国][familysearch.org 中國族譜收藏 1239-2014年](https://www.familysearch.org/search/collection/1787988) 或  [familysearch.org 家譜圖像](https://www.familysearch.org/records/images/)   
    参考「[09 香港中文大学图书馆](https://github.com/deweizhu/bookget/wiki/09-%E9%A6%99%E6%B8%AF%E4%B8%AD%E6%96%87%E5%A4%A7%E5%AD%A6%E5%9B%BE%E4%B9%A6%E9%A6%86)」编写 cookie.txt 方法。(已失效)~~
```
https://www.familysearch.org/ark:/61903/3:1:3QS7-L9SM-C8KN?wc=3X27-MNY%3A1022211401%2C1021934502%2C1021937102%2C1021937602%2C1022419701&cc=1787988
https://www.familysearch.org/ark:/61903/3:1:3QS7-L9S9-WS92?view=explore&groupId=M94X-6HR
https://www.familysearch.org/records/images/image-details?rmsId=TH-1942-28835-18124-44&imageGroupNumbers=005549672
https://www.familysearch.org/ark:/61903/3:1:3QSQ-G9MC-ZS8F-4?cat=1101921
```
11. [美国][史密森尼学会Smithsonian Institution](https://www.si.edu/) [中国艺术合集](https://asia-archive.si.edu/collections-area/chinese/)   
    注：中国艺术合集，需要手动查找IIIF **View Manifest** 或 **View Mirador Viewer** 链接，即格式类似下面第2、第3行URL。
```
https://www.si.edu/object/thatched-hut-dreaming-immortal:fsg_F1939.60
https://iiif.si.edu/mirador/?manifest=https://ids.si.edu/ids/manifest/FS-F1939.60_Stitched
https://ids.si.edu/ids/manifest/FS-F1939.60_Stitched
```
12. [美国][柏克莱加州大学东亚图书馆](https://digicoll.lib.berkeley.edu/search?&sf=title&so=a&rm=&p=collection%3A%27EAL%20Chinese%20Rare%20Books%27&ln=en)
```
https://digicoll.lib.berkeley.edu/record/73448?ln=en
```

### 日本数字图书馆：

1. [日本][京都大学图书馆](https://rmda.kulib.kyoto-u.ac.jp/)

```
https://rmda.kulib.kyoto-u.ac.jp/item/rb00024956
```
2. [日本][国立国会图书馆](http://dl.ndl.go.jp/)
```
https://dl.ndl.go.jp/pid/2545997
```
3. [日本][E国宝e-Museum]( https://emuseum.nich.go.jp/)
```
https://emuseum.nich.go.jp/detail?content_base_id=100168&content_part_id=009&langId=zh&webView=
```
4. [日本][宫内厅书陵部](https://db2.sido.keio.ac.jp/kanseki/T_bib_search.php)
```
https://db2.sido.keio.ac.jp/kanseki/T_bib_frame.php?id=006754
```
5. [日本][东京大学东洋文化研究所](http://shanben.ioc.u-tokyo.ac.jp/list.php)
```
http://shanben.ioc.u-tokyo.ac.jp/main_p.php?nu=C5613401&order=rn_no&no=00870
```

6. [日本][国立公文书馆（内库文库）](https://www.digital.archives.go.jp/)
```
https://www.digital.archives.go.jp/DAS/meta/listPhoto?LANG=default&BID=F1000000000000095447&ID=&NO=&TYPE=
```
7. [日本][东洋文库]( http://dsr.nii.ac.jp/toyobunko/index.html.ja)
```
http://dsr.nii.ac.jp/toyobunko/XI-6-A-16/V-1/
```
8. [日本][早稻田大学图书馆](https://www.wul.waseda.ac.jp/kotenseki/search.php)
```
https://archive.wul.waseda.ac.jp/kosho/ri08/ri08_01899/
```
9. [日本][国書數據庫（古典籍）](https://kokusho.nijl.ac.jp/)   
```
https://kokusho.nijl.ac.jp/biblio/100270332
```

10. [日本][京都大学人文科学研究所 - 东方学数字图书博物馆](http://kanji.zinbun.kyoto-u.ac.jp/db-machine/toho/html/top.html)
```
http://kanji.zinbun.kyoto-u.ac.jp/db-machine/toho/ShiSanJingZhuShu/html/A002menu.html
```

11. [日本][国立历史民俗博物馆](https://khirin-a.rekihaku.ac.jp/)
```
单册URL:
https://khirin-a.rekihaku.ac.jp/sohanshiki/h-172-1
https://khirin-a.rekihaku.ac.jp/sohanshiki/h-173-1

多册URL，使用和“批量下载”相同格式，但是无需修改config.ini中配置。
如：第1-9册，第10-90册。用圆括号包围数字。   

https://khirin-a.rekihaku.ac.jp/sohanshiki/h-172-(1-90)
https://khirin-a.rekihaku.ac.jp/sohankanjo/h-173-(1-61)
```
12. [日本][市立米泽图书馆](https://www.library.yonezawa.yamagata.jp/dg/zen.html)
```
https://www.library.yonezawa.yamagata.jp/dg/AA001_view.html
https://www.library.yonezawa.yamagata.jp/dg/AA002_view.html
```
13. [日本][庆应义塾大学图书馆](https://dcollections.lib.keio.ac.jp/ja/kanseki)
```
https://dcollections.lib.keio.ac.jp/ja/kanseki/110x-24-1
```
14. [日本][关西大学图书馆](https://www.iiif.ku-orcas.kansai-u.ac.jp/books)
```
https://www.iiif.ku-orcas.kansai-u.ac.jp/books/210185040#?page=1
```
15. [日本][駒澤大學電子貴重書庫](http://repo.komazawa-u.ac.jp/opac/repository/collections/)
```
http://repo.komazawa-u.ac.jp/opac/repository/collections/37751/
```
16. [日本][大阪府立圖書館](http://e-library2.gprime.jp/lib_pref_osaka/da/searchCommon)
```
http://e-library2.gprime.jp/lib_pref_osaka/da/detail?tilcod=0000000005-00150775
```
17. [日本][東京国立博物館](https://webarchives.tnm.jp/dlib/search)
```
https://webarchives.tnm.jp/dlib/detail/615
```
18. [日本][龍谷大學圖書館-貴重資料](https://da.library.ryukoku.ac.jp/)
```
https://da.library.ryukoku.ac.jp/page/220901
```


### 其它数字图书馆：
1. [世界][國際敦煌項目](http://idp.nlc.cn/)   
   注：需先搜索关键词，例如`8210`，并且URL中含有`uid=xxxx`，短时间内有效，请在搜索结果后尽快下载。
```
http://idp.nlc.cn/database/oo_scroll_h.a4d?uid=47355195088;recnum=0;index=2
```
2. [韩国][奎章閣韓國語研究所](https://kyudb.snu.ac.kr/book/list.do)   
   注：在图书简介页面，右侧稍下方有 `URL복사` 链接，点击后可获取当前图书URL。
```
https://kyudb.snu.ac.kr/book/view.do?book_cd=GR35058_00
https://kyudb.snu.ac.kr/book/view.do?book_cd=KA00055_00
https://kyudb.snu.ac.kr/pf01/rendererImg.do?item_cd=JWS&book_cd=GK12719_00&vol_no=0001&page_no=000a
https://kyudb.snu.ac.kr/book/view.do?book_cd=GC02365_00
```

3. [韩国][国立历史研究所](https://sillok.history.go.kr/mc/main.do)   
   注：只测试下载【明实录、清实录】
```
https://sillok.history.go.kr/imageViewer/?levelId=msilok_001
https://sillok.history.go.kr/qImageViewer/?levelId=qsilok_002
```
4. [韩国][国家图书馆](https://www.dlibrary.go.kr/)  
   注：请阅读 [11 韩国国家图书馆](https://github.com/deweizhu/bookget/wiki/11-%E9%9F%A9%E5%9B%BD%E5%9B%BD%E5%AE%B6%E5%9B%BE%E4%B9%A6%E9%A6%86)
```
https://lod.nl.go.kr/page/CNTS-00047981911
https://lod.nl.go.kr/page/CNTS-00076977176
https://lod.nl.go.kr/page/CNTS-00047968483
```

5. [俄罗斯][国家图书馆](https://search.rsl.ru/en#ef=1&af=1&l=315)  
```
https://viewer.rsl.ru/ru/rsl01008472836?page=1&rotate=0&theme=white
```

6. [越南][汉喃古籍文献典藏数位化计划](https://lib.nomfoundation.org/collection/1/)
```
https://lib.nomfoundation.org/collection/1/volume/357/
```