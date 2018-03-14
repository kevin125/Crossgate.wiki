# coordinateinfo文件格式

文件头 0x01<br>
每块数据长 0x0A<br>
`typedef struct tagCoordinateInfo{`<br>
&ensp;&ensp;&ensp;&ensp;`unsigned int AnimeID; // 动画的id`<br>
&ensp;&ensp;&ensp;&ensp;`unsigned int binfileOffset; // 在coordinate.bin中的偏移位置`<br>
&ensp;&ensp;&ensp;&ensp;`unsigned short dataNum; // 表示有多少组coordinate数据`<br>
`} CoordinateInfo;`<br>
<br>
# coordinate文件格式<br>
没有文件头<br>
每块数据长 0x08<br>
`typedef struct tagCoordinate{`<br>
&ensp;&ensp;&ensp;&ensp;`unsigned int GraphicIndex; // 图档的内存索引编号，这个值并非图档的地图元素编号`<br>
&ensp;&ensp;&ensp;&ensp;`short xoffset; // 图档的x轴偏移量`<br>
&ensp;&ensp;&ensp;&ensp;`short yoffset; // 图档的y轴偏移量`<br>
`} Coordinate;`