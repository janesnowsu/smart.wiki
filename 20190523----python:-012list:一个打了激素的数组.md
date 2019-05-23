list1=[123]
list2=[456]
list3=list1+list2
list3=[123,456]
but list做拼接,+两边的数据类型均是list 
eg: list1+["拼接"]
dir(list)查询list的方法
sort:用指定的方式对list 元素进行排序 
list 分片=拷贝
eg:
>>> list1=[3,2,1]
	       
>>> list2=list1
	       
>>> list3=list1[:]
	       
>>> list2
	       
[3, 2, 1]
>>> list3
	       
[3, 2, 1]
>>> list1.sort()
	       
>>> list1
	       
[1, 2, 3]
>>> list2
	       
[1, 2, 3]
>>> list3
	       
[3, 2, 1]
>>> 


