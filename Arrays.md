# 简介
Java数组用来存储固定数量的相同类型元素。是重要的数据结构。

### 声明、创建、初始化数组
    String[] array = new String[]{"hello","hi"};

### 复制数组
    String[] arrayCopy = array.clone();

### 反转数组
```Java
public static void reverse(int[] array){
	int[] result = new int[array.length];
	for (int i = 0 , j = array.length -1 ; i < array.length; i++,j--) {
		result[i] = array[j];
	}
}
```

### 遍历数组
#### 1.for循环
```Java
for (int i = 0; i < array.length; i++) {
   System.out.println(array[i]);
}    
```
#### 2.foreach循环
```Java
for (String str : array) {
   System.out.println(str); 
}
```
***
# Arrays类
Arrays类包含了很多操作数组的静态方法，和一个允许将数组作为List来查看的静态工厂。
以下为简单示例，可查看JDK源码了解实现细节
### Arrays.sort(array)
>int[ ] 数组为例  {1,6,3,2} 排序后为 {1,2,3,6} 
```Java
int[] array = new int[]{1,6,3,2};
Arrays.sort(array);
for (int i = 0; i < array.length; i++) {
	System.out.println(array[i]);
}
```
### Arrays.binarySearch(array , key)
使用二分法从指定的数组中搜索指定的值，返回指定值的索引位置。搜索前必须对数组先进行排序。
>int[ ] 数组为例  {1,6,3,2} 排序后为 {1,2,3,6}，排序后元素2的索引位置为1 
```Java
int[] array = new int[]{1,6,3,2};
Arrays.sort(array);
int index = Arrays.binarySearch(array,2); //排序后结果为1 ，如未排序结果为-2 
```

### Arrays.equals(array1,array2)
两个数组的元素一样且顺序相同则相等
>int[ ] 数组为例  {1,6,3,2}
```Java
int[] array1 = new int[]{1,6,3,2};
int[] array2 = new int[]{1,6,3,2};
boolean flag = Arrays.equals(array1, array2);//true
```

### Arrays.fill(array, val)
为数组的每个元素分配指定的值
>int[ ] 数组为例 
```Java
int[] array = new int[2];
Arrays.fill(array, 5);
System.out.println(array[0]+":"+array[1]); //5 5
```

### Arrays.copyOf(array , newLength)
截断或者扩充数组, 扩充的元素用0填充。
>int[ ] 数组为例  {1,6,3,2}
```Java
int[] array = new int[]{1,6,3,2};
int[] arrayCopy = Arrays.copyOf(array, 6);
for (int i : arrayCopy) {
	System.out.print(i); // 1 6 3 2 0 0
}
```
### Arrays.copyOfRange(array , from, to)
复制指定范围的元素到一个新的数组
>int[ ] 数组为例  {1,6,3,2}
```Java
int[] array = new int[]{1,6,3,2};
int[] arrayCopy = Arrays.copyOfRange(array, 1, 3);
for (int i : arrayCopy) {
	System.out.print(i);
}
```
### Arrays.toString(array)
以字符串的方式表示数组
>int[ ] 数组为例  {1,6,3,2}
```Java
int[] array = new int[]{1,6,3,2};
String string = Arrays.toString(array);
System.out.println(string); //[1,6,3,2]
```
### Arrays.asList(array)
返回一个包含指定数组的List ，需要ArrayList包装后才可使用List类的方法
>int[ ] 数组为例  {1,6,3,2}
```Java
int[] array = new int[]{1,6,3,2};
List<int[]> list = new ArrayList<int[]>(Arrays.asList(array));
list.add(new int[]{1,2});
for (int[] is : list) {
	for(int i : is){
		System.out.print(i);
	}
	System.out.println();
}
```






