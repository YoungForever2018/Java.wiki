# 简介
Java数组用来存储固定数量的相同类型元素。是重要的数据结构。

### 声明、创建、初始化数组
    String[] array = new String[]{"hello","hi"};

### 复制数组
    String[] arrayCopy = array.clone();`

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
Arrays类包含了很多操作数组的静态方法，和一个允许将数组作为列表来查看的静态工厂。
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
```Java
int[] array1 = new int[]{1,6,3,2};
int[] array2 = new int[]{1,6,3,2};
boolean flag = Arrays.equals(array1, array2);//true
```











