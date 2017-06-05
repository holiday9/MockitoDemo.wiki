## 泛型方法

理解泛型方法：自己创建一个泛型方法.


#### 通用方法的定义

```
package rommel.mockitodemo.generics;

/**
 * Created by yuan on 2017/6/5.
 */

public class Generics {
    // (1)处的声明告诉编译器(2)(3)处的T是泛型。
    // (3)处的声明告诉编译器(4)处的T的类型在我这里
    // (3)决定了(4)(2)的类型
    public static <T>/*(1)*/ T/*(2)*/ getObject(Class<T>/*(3)*/ c) throws IllegalAccessException, InstantiationException {
        T/*(4)*/ instance = c.newInstance();

        return instance;
    }
}
```

#### 测试类

```


package rommel.mockitodemo;

import org.junit.Assert;
import org.junit.Test;

import rommel.mockitodemo.generics.Generics;
import rommel.mockitodemo.generics.Stu;

/**
 * Created by yuan on 2017/6/5.
 */

public class GenericsTest {
    @Test
    public void shouldReturnNormalStu() throws InstantiationException, IllegalAccessException {
        Object stuObj = Generics.getObject(Stu.class);

        Assert.assertTrue(stuObj instanceof Stu);
        Stu stu = (Stu) stuObj;
        Assert.assertEquals("xiaoming", stu.name);
    }
}

package rommel.mockitodemo.generics;

/**
 * Created by yuan on 2017/6/5.
 */

public class Stu {
    public String name = "xiaoming";
}

```
