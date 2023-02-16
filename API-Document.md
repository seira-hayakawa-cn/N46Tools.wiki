介绍API相关信息。

* [Homepage](#Homepage)
* [Message](#Message)

# Homepage

获取官方网站中的相关信息。

### API List
* [get_news](#get_news)
* [get_schedule](#get_schedule)
* [get_blog](#get_blog)
* [get_member](#get_member)
* [get_mobile_headlines](#get_mobile_headlines)
* [get_single_member_filter](#get_single_member_filter)

## get_news

获取新闻。

### Parameters
|name|type|description|
|---|---|---|
|`date`|str|日期字符串，形如`YYYYMM`或`YYYYMMDD`|
|`category`|str|分类，共有10个分类: meet, live, goods, release, tv, radio, musical, book, web, others|
|`count`|int|返回数量，默认为10|
|`start`|int|起始下标，默认为0|

### Return
`Dict[str, Union[str, List[Dict[str, str]]]]`: 新闻Dict。

### Example

#### Code
```python
from N46Tools import Homepage

blog_info = Homepage.get_news()
```

#### Result
```json
{
  "count": "114514"
  "data": [
    {
      "code": "114514",
      "title": "...",
      "date": "1919/08/10 19:00:00",
      "text": "...",
      "cate": "other",
      "link_url": "https://www.nogizaka46.com/s/n46/news/detail/114514?ima=1919&pri1=202302",
      "arti_code": ""
    },
    ...more
  ]
}
```


## get_schedule

获取日程。

### Parameters
|name|type|description|
|---|---|---|
|`member_name`|str|成员英语姓名|
|`date`|str|日期字符串，形如`YYYYMM`或`YYYYMMDD`|
|`category`|str|分类，共有10个分类: meet, live, goods, release, tv, radio, musical, book, web, others|

### Return
`Dict[str, Union[str, List[Dict[str, Union[str, List[str]]]]]]`: 日程Dict。

### Example

#### Code
```python
from N46Tools import Homepage

blog_info = Homepage.get_schedule()
```

#### Result
```json
{
  "count": "6"
  "data": [
    {
      "code": "114514",
      "title": "...",
      "date": "1919/08/10 19:00:00",
      "text": "...",
      "start_time": "08:00",
      "end_time": "10:00",
      "cate": "tv",
      "link": "www.nogizaka46.com/s/n46/media/detail/114514?ima=1919&pri1=202302&wd00=2023&wd01=02&wd02=1",
      "arti_code": [
        ["1919"],
        ["810"]
      ]
    },
    ...more
  ]
}
```

## get_blog

获取博客。

### Parameters
|name|type|description|
|---|---|---|
|`member_name`|str|成员英语姓名|
|`count`|int|返回数量，默认为8|
|`start`|int|起始下标，默认为0|


### Return
`Dict[str, Union[str, List[Dict[str, str]]]]`: 博客Dict。

### Example

#### Code
```python
from N46Tools import Homepage

blog_info = Homepage.get_blog()
```

#### Result
```json
{
  "count": "114514"
  "data": [
    {
      "code": "114514",
      "title": "...",
      "date": "1919/08/10 19:00:00",
      "text": "...",
      "img": "https://www.nogizaka46.com/",
      "link": "https://www.nogizaka46.com/s/n46/diary/detail/114514?ima=1919",
      "arti_code": "114514",
      "artist_img": "https://www.nogizaka46.com/",
      "name": "..."
    },
    ...more
  ]
}
```


## get_member

获取成员信息列表。

### Return
`List[Dict[str, str]]`: 博客列表。

## get_mobile_headlines

获取Nogizaka46 Mobile的头条消息列表。

### Return
`List[Dict[str, str]]`: 博客列表。

## get_single_member_filter

获取每一张单曲的选拔成员列表与“福神”成员列表。

### Return
`Dict[str, Union[str, List[Dict[str, Union[str, List[List[str]]]]]]]`: 单曲Dict。


# Message

获取Nogizaka46 Message APP中的信息。