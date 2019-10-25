Welcome to the LeetCode-Java wiki!

```python
package testPackage;

interface newStatement{
    public void returnString();
}

class newStatement1 implements newStatement{
    @Override
    public void returnString() {
        System.out.println("return statement1");
    }
}

class newStatement2 implements newStatement{
    @Override
    public void returnString() {
        System.out.println("return statement2");
    }
}

public class testOverride{

    public static void returnString(newStatement newstate){
        newstate.returnString();
    }


    public static void main(String[] args){

        newStatement n1 = new newStatement1();
        newStatement n2 = new newStatement2();

        returnString(n1);
        returnString(n2);

    }

    
}
```
