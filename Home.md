<div dir="rtl">


# الگوی طراحی استراتژی
الگوی استراتژی یک الگوی طراحی رفتاری (behavioral) است که امکان انتخاب یک الگوریتم را در زمان اجرا فراهم می کند

ویژگی اصلی این الگو این است که کلاینت مجموعه ای از الگوریتم ها را دارد که در آنها الگوریتم خاصی برای استفاده در زمان اجرا انتخاب می شود. این الگوریتم ها بین استراتژی ها قابل تعویض هستند.

مزایای الگوی استراتژی
الگوی استراتژی چندین مزیت دارد:

* جابجایی بین الگوریتم های مختلف (استراتژی ها) در زمان اجرا آسان است زیرا از چند شکلی (polymorphism) در رابط ها استفاده می شود.
* کد تمیز، زیرا از کدهای پر از شرط (غیر پیچیده) اجتناب می شود.
* کدهای تمیز بیشتر، زیرا نگرانی ها را به کلاس ها (یک کلاس برای هر استراتژی) انتقال داده می شود.


## مثال در java
### interface استراتژی

<div dir="ltr">

```
public interface PaymentStrategy {
	public void pay(int amount);
}
```

```
public class CreditCardStrategy implements PaymentStrategy {
	private String name;
	private String cardNumber;
	private String cvv;
	private String dateOfExpiry;
	public CreditCardStrategy(String nm, String ccNum, String cvv, String expiryDate){
		this.name=nm;
		this.cardNumber=ccNum;
		this.cvv=cvv;
		this.dateOfExpiry=expiryDate;
	}
	@Override
	public void pay(int amount) {
		System.out.println(amount +" paid with credit/debit card");
	}
}
```

```
public class PaypalStrategy implements PaymentStrategy {
	private String emailId;
	private String password;	
	public PaypalStrategy(String email, String pwd){
		this.emailId=email;
		this.password=pwd;
	}	
	@Override
	public void pay(int amount) {
		System.out.println(amount + " paid using Paypal.");
	}
}
```

```
public class Item {
	private String upcCode;
	private int price;	
	public Item(String upc, int cost){
		this.upcCode=upc;
		this.price=cost;
	}
	public String getUpcCode() {
		return upcCode;
	}
	public int getPrice() {
		return price;
	}
}
```

```
import java.text.DecimalFormat;
import java.util.ArrayList;
import java.util.List;

public class ShoppingCart {

	//List of items
	List<Item> items;
	
	public ShoppingCart(){
		this.items=new ArrayList<Item>();
	}
	
	public void addItem(Item item){
		this.items.add(item);
	}
	
	public void removeItem(Item item){
		this.items.remove(item);
	}
	
	public int calculateTotal(){
		int sum = 0;
		for(Item item : items){
			sum += item.getPrice();
		}
		return sum;
	}
	
	public void pay(PaymentStrategy paymentMethod){
		int amount = calculateTotal();
		paymentMethod.pay(amount);
	}
}
```

```
public class ShoppingCartTest {

	public static void main(String[] args) {
		ShoppingCart cart = new ShoppingCart();
		
		Item item1 = new Item("1234",10);
		Item item2 = new Item("5678",40);
		
		cart.addItem(item1);
		cart.addItem(item2);
		
		//pay by paypal
		cart.pay(new PaypalStrategy("myemail@example.com", "mypwd"));
		
		//pay by credit card
		cart.pay(new CreditCardStrategy("Pankaj Kumar", "1234567890123456", "786", "12/15"));
	}

}
```



<div dir="rtl">

## استرتژی در  javascript

![image](https://user-images.githubusercontent.com/90691787/177106197-eedaec2c-4633-4f09-b36f-8e6bc7d33c2e.png)
![image](https://user-images.githubusercontent.com/90691787/177106421-df7967ef-01c4-44f1-bd20-9df02d64eca6.png)
![image](https://user-images.githubusercontent.com/90691787/177106439-a177b6f8-ac53-4602-a478-623b67a7e7e6.png)
![image](https://user-images.githubusercontent.com/90691787/177106460-76cfbee9-5fa3-4828-be75-ab21bc600fc3.png)
![image](https://user-images.githubusercontent.com/90691787/177106479-89537d67-b7fc-461c-8a90-18b53df16736.png)
