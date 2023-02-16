本章将介绍如何在本项目中指定成员。

# Introduction

每个成员都拥有一个`homepage_id`用于查询官方网站中关于该成员的信息，同时拥有一个`message_id`用于查询Nogizaka46 Message APP中关于该成员的信息。

# Get Member Info by English Name

在本项目中，若想要得到某一个成员的相关信息，只需将API中的`member_name`参数指定为该成员的**英文名**即可。

例如，若想获得早川圣来最近的博客数据，只需在`get_blog`方法中指定`member_name='seira hayakawa'`即可。
```python
from N46Tools import Homepage

blog_info = Homepage.get_blog(member_name='seira hayakawa')
```

# Member Info Details

以下是详细的成员信息对照表。

|English Name|Japanese Name|Japanese Name (Kana)|Homepage ID|Message ID|Generation|
|-----|-----|-----|-----|-----|-----|
|`hina okamoto`|岡本姫奈|おかもと ひな|55401|50|5|
|`sakura kawasaki`|川﨑桜|かわさき さくら|55400|53|5|
|`teresa ikeda`|池田瑛紗|いけだ てれさ|55397|47|5|
|`mao ioki`|五百城茉央|いおき まお|55396|46|5|
|`aruno nakanishi`|中西アルノ|なかにし あるの|55395|56|5|
|`iroha okuda`|奥田いろは|おくだ いろは|55394|52|5|
|`nao tomisato`|冨里奈央|とみさと なお|55393|55|5|
|`aya ogawa`|小川彩|おがわ あや|55392|51|5|
|`satsuki sugawara`|菅原咲月|すがわら さつき|55391|54|5|
|`nagi inoue`|井上和|いのうえ なぎ|55389|49|5|
|`nao yumiki`|弓木奈於|ゆみき なお|55387|44|4|
|`miyu matsuo`|松尾美佑|まつお みゆ|55386|42|4|
|`runa hayashi`|林瑠奈|はやし るな|55385|41|4|
|`rika sato`|佐藤璃果|さとう りか|55384|35|4|
|`haruka kuromi`|黒見明香|くろみ はるか|55383|34|4|
|`rei seimiya`|清宮レイ|せいみや れい|48014|37|4|
|`yuri kitagawa`|北川悠理|きたがわ ゆり|48012|33|4|
|`saya kanagawa`|金川紗耶|かながわ さや|48010|32|4|
|`mio yakubo`|矢久保美緒|やくぼ みお|48019|43|4|
|`seira hayakawa`|早川聖来|はやかわ せいら|48018|40|4|
|`sayaka kakehashi`|掛橋沙耶香|かけはし さやか|48009|31|4|
|`haruka kaki`|賀喜遥香|かき はるか|48008|30|4|
|`ayame tsutsui`|筒井あやめ|つつい あやめ|48017|39|4|
|`mayu tamura`|田村真佑|たむら まゆ|48015|38|4|
|`yuna shibata`|柴田柚菜|しばた ゆな|48013|36|4|
|`sakura endo`|遠藤さくら|えんどう さくら|48006|29|4|
|`yuuki yoda`|与田祐希|よだ ゆうき|36760|28|3|
|`ayanochristie yoshida`|吉田綾乃クリスティー|よしだ あやのくりすてぃー|36759|27|3|
|`mizuki yamashita`|山下美月|やました みづき|36758|26|3|
|`hazuki mukai`|向井葉月|むかい はづき|36757|25|3|
|`reno nakamura`|中村麗乃|なかむら れの|36756|24|3|
|`kaede sato`|佐藤楓|さとう かえで|36755|23|3|
|`tamami sakaguchi`|阪口珠美|さかぐち たまみ|36754|22|3|
|`shiori kubo`|久保史緒里|くぼ しおり|36753|21|3|
|`minami umezawa`|梅澤美波|うめざわ みなみ|36751|19|3|
|`renka iwamoto`|岩本蓮加|いわもと れんか|36750|18|3|
|`riria ito`|伊藤理々杏|いとう りりあ|36749|17|3|
|`ayane suzuki`|鈴木絢音|すずき あやね|17378|12|2|
|`manatsu akimoto`|秋元真夏|あきもと まなつ|7639|1|1|
|`asuka saito`|齋藤飛鳥|さいとう あすか|264|3|1|
|`miku ichinose`|一ノ瀬美空|いちのせ みく|55390|48|5|