## 简介
创建型模式，提供创建对象的方式。

    Interface interface = xxxFactory.getInstance("String className");
1.优点：更好的扩展性。整个创建过程中不涉及具体的实现类，达到封装效果。避免在构造函数中做大量初始化工作，尽量拆分、封装代码<br/>
2.缺点：增加类之间的依赖度和系统复杂度。

***

## 工厂的两种实现方式  
### 工厂方法 
>1.示例图

![](https://github.com/YoungForever2018/Java/blob/master/Java/src/designMode/factory/factory.png)

>2.简单的代码实例
```Java
/**Step1 Create Interface*/
public interface Animal {
    void walk();
}

/**Step2 Create Class implements Interface*/
public class Person implements Animal {
    @Override
    public void walk() {
        System.out.println("people walk");
    }
}

public class Dog implements Animal {
    @Override
    public void walk() {
	System.out.println("Dog walk");
    }
}

public class Cat implements Animal {
    @Override
    public void walk() {
	System.out.println("Cat walk");
    }
}

/**Step3 Create Factory ,Use to Create Object with the specified className*/
public class AnimalFactory {
    public static Animal getInstance(String className){
	if(className==null){
		return null;
	}
	
	if(className.equalsIgnoreCase("Person")){
		return new Person();
	}else if (className.equalsIgnoreCase("Dog")){
		return new Dog();
	}else if (className.equalsIgnoreCase("Cat")){
		 return new Cat();
	}
	return null;
    }
}

/**Test*/
public class TestAnimalFactory {
    public static void main(String[] args) {
	walk("Dog");
    }	
    public static void walk(String className) {
	Animal animal = new AnimalFactory().getInstance(className);
	animal.walk();
    }
}
```

***


### 抽象工厂