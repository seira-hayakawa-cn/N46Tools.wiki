介绍API相关信息。

# Homepage

获取官方网站中的相关信息。

## def get_news

|name|type|description|
|---|---|---|
|`date`|str|日期字符串，形如`YYYYMM`或`YYYYMMDD`|
|`category`|str|分类，共有10个分类: meet, live, goods, release, tv, radio, musical, book, web, others|
|`count`|int|返回数量，默认为10|
|`start`|int|起始下标，默认为0|

获取新闻。

Return `List[Dict[str, str]]`: 新闻列表。