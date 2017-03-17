一丶版本：
1.1.1：
1.支持地区级联选择，部门级联选择，菜单分类级联选择等无限极分类操作
二、参数说明：
/*下拉框创建数量，默认为个类型：数字*/
selectNum: 3
/*下拉框的样式，默认为宽度像素类型：对象*/
selectCss: {
"width": 100
}
/*地区选择之后获取值和文本的选择器，默认为#hidAreaId和#hidAreaName 类型：字符串**/
assignValueSelector: "#hidAreaId"
assignTextSelector: "#hidAreaName"
/*ajaxURL连接地址，默认为地区选择地址类型：字符串*/
ajaxUrl: "/tools/Area_ajax.ashx"
/*最顶级ID ，默认为类型：字符串*/
parentId: "0"
/*是否自动创建下拉选择框，默认为自动创建类型：布尔值*/
isAutoCreateSelect: true
/*是否自动给第一个选择赋值,默认为为第一个赋值类型：布尔值*/
isAssignFirstValue: true
/*是否自动赋值，默认为不自动赋值类型：布尔值*/
isAutoAssignValue: false
/*是否启用缓存，默认为启用类型：布尔值*/
isEnableCache: false
/*下拉框需要绑定的数据列表，格式为2,3,4*/
selectDataList:"2,3,4"
/*绑定数据的分割字符串格式为','*/
selectSplitChar:','
三、使用说明：
$("#divArea").CascadeSelect({
	ajaxUrl: "/tools/CascadeSelect.ashx",
	isAutoAssignValue: true,
	selectDataList: $("#hidAreaId").val(),
	selectSplitChar: ','
});
* 将文件夹中的一般处理程序放到网站下，然后将地址赋值给ajaxUrl就行。

有问题请加QQ：727692901 进行交流