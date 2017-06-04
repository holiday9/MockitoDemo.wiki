### 创建待测试类

创建包含了android中TextUtils.isEmpty(...)的类

```

package rommel.mockitodemo.powermock;

import android.text.TextUtils;

public class Employee {
    public String name = "";

    public Employee() {

    }

    public Employee(String name) {
        this.name = name;
    }

    public boolean isNameValid() {
        return !TextUtils.isEmpty(name);
    }
}

```


### mock、测试

添加测试类的注解，必须有得用powerRunner作为junit4的runner


```
@RunWith(PowerMockRunner.class)
@PrepareForTest(TextUtils.class)
public class EmployeeTest {
	// ... 
}
```

在测试类中mock静态方法

```
    @Before
    public void setup() {
        PowerMockito.mockStatic(TextUtils.class);
        
        PowerMockito.when(TextUtils.isEmpty(any(CharSequence.class))).thenAnswer(new Answer<Boolean>() {
            @Override
            public Boolean answer(InvocationOnMock invocationOnMock) throws Throwable {
                CharSequence str = (CharSequence) invocationOnMock.getArguments()[0];
                if (str == null || str.length() == 0)
                    return true;
                else
                    return false;
            }
        });
    }
    
    
    @Test
    public void testEmptyName() {
        Employee employee = new Employee("");
        Assert.assertFalse(employee.isNameValid());
    }    
```


### code location

e377568







