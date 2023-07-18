### Summary
"There is no answer, only a promise with co-workers." (by Mr.Big)

코드 컨벤션이란 무엇일까? <br/>
오랜 시간 실무를 경험하며 스스로에게 되물었던 해묵은 질문이다. <br/><br/>

"이것이다!" 확신했던 시절도 있었다. 그러다가도 "맞나?" 라고 다시 의문이 들기도 한다.<br/>
"그렇기에 이것이 '코드 컨벤션'이다!". 라고 명확히 말하기는 여전히 어렵다. <br/><br/>

다만, 확실한 것은 코드 컨벤션은 반드시 지켜야 하는 '율법'과는 거리가 멀다. <br/>
대신 작업자들 간의 신뢰를 바탕으로 한 우리들의 '약속'에 가깝다. <br/><br/>
그렇기 때문에 정답은 없다. <br/><br/>
다만, 실무 경험을 토대로 좀 더 나을 수 있는 대안 또는 방향성을 제시해볼 뿐이다. <br/>

----------------------------
### 1. CRUD Operations:
- 기본적인 CRUD (Create, Read, Update, Delete) 작업시 다음과 같이 명명하기로 한다:
	+ create, save, or add for creating a new entity.
	+ get, find, or retrieve for retrieving an entity or a list of entities.
	+ update or edit for updating an existing entity.
	+ delete or remove for deleting an entity.

----------------------------
### 2. Business Operations:

- 특정 비즈니스 논리 또는 작업을 수행하는 메서드의 경우 작업 목적을 반영하는 설명적이고 의미 있는 이름을 사용하기로 한다.
	+ 
```
public Product calculateDiscountedPrice(Product product) {
    // Code to calculate the discounted price of a product
}
```
```
public void processPayment(Order order) {
    // Code to process the payment for an order
}
```
```
public List<User> findUsersByRole(Role role) {
    // Code to find users based on a specific role
}
```
- 동사를 사용하여 수행 중인 작업을 나타내기로 한다.
	+ ex) calculateTotal, sendEmail, approveRequest

----------------------------
### 3. Naming Conventions:

- 메소드 이름은 CamelCase를 사용한다.
	+ Class and Interface Names: CamelCase, with the first letter capitalized (e.g., MyClass, MyInterface).
	+ Method and Variable Names: camelCase, with the first letter in lowercase (e.g., myMethod, myVariable).
	+ Constant Names: UPPERCASE_WITH_UNDERSCORES (e.g., MY_CONSTANT).
	+ Package Names: Lowercase, separated by periods (e.g., com.example.project).

- 간결하면서도 방법의 목적을 충분히 설명하는 이름을 사용한다.

```
public String getFileExtension(String fileName) {
    // Code to extract the file extension from a given file name
}
```
```
public int calculateSum(int a, int b) {
    // Code to calculate the sum of two integers
}
```
```
public boolean isPalindrome(String str) {
    // Code to check if a given string is a palindrome
}
```
- 모호하거나 이해하기 어려울 수 있는 약어나 두문자어를 사용하지 마십시오.
```
public void calcTotPrice(Product product) {
    // Code to calculate the total price of a product
}
```

```
public boolean isUsrAuth(String usr, String pwd) {
    // Code to check if a user is authenticated based on the provided credentials
}
```

```
public List<Prod> getAllProds() {
    // Code to retrieve all products
}
```

```
public String getFCont(String fp) {
    // Code to retrieve the content of a file given its file path
}
```

----------------------------
### 4. Code Formatting:

Indentation: 4 spaces per indentation level (no tabs).
<br/>Line Length: 80-120 characters per line.
<br/>Braces: Opening braces on the same line, closing braces on a new line.
<br/>Blank Lines: Use blank lines to separate logical sections of code for improved readability.
<br/>Comments: Use descriptive comments to explain code functionality and intent.

----------------------------
### 5. Code Organization:

<br/><br/>Class Structure: Place package statements, import statements, class/interface declarations, and method declarations in a logical order.
<br/><br/>Access Modifiers: Explicitly specify access modifiers (public, private, protected) for classes, methods, and variables.
<br/><br/>Class Member Ordering: Organize class members (fields, constructors, methods) in a consistent and logical order.
<br/><br/>It's worth noting that coding conventions can vary among programming languages, frameworks, and development teams. While the Java code convention is <br/><br/>widely followed in the Java community, it's essential to adhere to the coding conventions specific to the language or framework you are working with. Additionally, within a team or organization, it's common to have their own coding conventions and style guides that may deviate slightly from the general conventions to meet specific requirements or preferences.


For example, let's consider a UserService with some common service methods:


``` java
public interface UserService {
	User createUser(User user);
	void updateUser(User user);
	void deleteUser(Long id);
	User getUserById(Long id);    
	List<User> getAllUsers();	
	boolean isEmailAvailable(String email);    
	void sendNotification(User user, String message);	
	User createUser(User user);
	void editUser(User user);
	void removeUser(Long id);
}

```

----------------------------
### 5. Avoid Using Reserved Words:

For instance, 
test, java, etc
