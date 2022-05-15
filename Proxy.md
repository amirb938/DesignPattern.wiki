<div dir="rtl">


# الگو طراحی پروکسی

توضیحات


## کاربرد

توضیحات
## مزایا
توضیحات

## معایب
توضیحات

## مثال یک
توضیحات
<div dir="ltr">

```java

public interface OfficeInternetAccess {  
    public void grantInternetAccess();  
}  

```

</div>

<div dir="ltr">

```java

public class RealInternetAccess implements OfficeInternetAccess {  
    private String employeeName;  
    public RealInternetAccess(String empName) {  
        this.employeeName = empName;  
    }  
    @Override  
    public void grantInternetAccess() {  
        System.out.println("Internet Access granted for employee: "+ employeeName);  
    }  
} 

```

</div>


<div dir="ltr">

```java

public class ProxyInternetAccess implements OfficeInternetAccess {  
    private String employeeName;  
    private RealInternetAccess  realaccess;  
    public ProxyInternetAccess(String employeeName) {  
        this.employeeName = employeeName;  
    }  
    @Override  
    public void grantInternetAccess()   {  
        if (getRole(employeeName) > 2)   {  
            realaccess = new RealInternetAccess(employeeName);  
            realaccess.grantInternetAccess();  
        } else {  
            System.out.println("No Internet access granted.");  
        }  
    }  
    public int getRole(String emplName) {  
            // Check role from the database based on Name and designation
           // return job level or job designation.
            return 3;  
    }  
}   

```

</div>

<div dir="ltr">

```java

public class ProxyPatternClient {  
    public static void main(String[] args)   
    {  
        OfficeInternetAccess access = new ProxyInternetAccess("Ghodsian");  
        access.grantInternetAccess();  
    }  
} 

```

</div>


## مثال دو

توضیحات


</div>