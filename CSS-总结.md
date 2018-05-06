1.当左右布局的两个div元素

<div class="cantainer">
	<div class="c1"></div>
	<div class="c2"></div>
</div>

c1，c2元素高度不等：如果要实现 c1和c2元素的高度相等可以设置 
width: 90%;
		margin: 50px auto;
		border: #333 solid 1px;
		padding: 10px;
		display: table;
		.c1 {
			display: table-cell;
height： 500px;
		}
		.c2 {
			display: table-cell;
		}


Table -tablecell常用的布局 总结
http://www.css88.com/archives/6308