# h1
```
# h1
```
## h2
```
## h2
```
### h3
```
### h3
```
#### h4
```
#### h4
```
##### h5
```
##### h5
```
###### h6
```
###### h6
```
---
```mermaid
gantt
    title 薬効時間
    dateFormat HH:mm
    axisFormat  %H-%M
    todayMarker off
    投与開始     : done, m1, 00:00, 1min
    section ハルシオン
    効果手前     : done,  a1, 00:00, 1h20min
    効果持続     :        a2, after a1  , 3h
    効果減弱     : active,a3, after a2  , 8h
    効果終了     : done,  a4, after a3, 24:00
    section デパス
    効果手前     : done,  b1, 00:00, 3h20min
    効果持続     :        b2, after b1  , 6h20min
    効果減弱     : active,b3, after b2  , 24:00
    section サイレース
    効果手前     : done,  c1, 00:00, 45min
    効果持続     :        c2, after c1  , 21h
    効果減弱     : active,c3, after c2  , 24:00
```
<pre>
</pre>
