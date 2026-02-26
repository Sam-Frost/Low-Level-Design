# Dependecy Injection

```java
// Tight Coupling, No DI, Dependecy Hardcoded Inside the Class
public class OrderService{
private PaymentService ps = new PaymentService();
private NotificationService ns = new NotificationService();
}
```

```java
// Loose Coupling, DI, Depedency Passed To Instance
public class OrderService{
private PaymentService ps;
private NotificationService ns;

    public OrderService(PaymentService ps, NotificationService ns){
        this.ps = ps;
        this.ns = ns;
    }
}
```

## Advantages :

- Swappable Components
- Testable With Mocks
- Follow Dependency Inversion
- Follow Open/Close Principle

## Types of DI :

1. Constructor Injection
   - Immutable
   - East To Test
2. Setter Injection
   - Mutable
3. Interface Injection

## When is DI Not Needed :

- Tiny Class With 0 Dependencies
- Static Utility Classes
- One off Script Classes

## Techincal Implmentation of DI :

```java
// Step 1 : Interface for swappable Concrete Implementation
interface NotificationSerivce{
    public void sendNotification(String message);
}

// Step 2: Concrete Class Implemenation, This is the swapable component
// Can be swapped with SmsNotification, PushNotification etc.
public class EmailNotification implements NotificationService {
    @Override
    public void sendNotification(String mesasge){
        System.out.println("Email Notification Sent : " + message);
    }
}

// Step 3 : Client of DI
// Depending on the type of NotificationService that is injected, the corresponding notification will be sent
public class User{
    private final NotificationService ns;

    public User(NotificationService ns){
        this.ns = ns;
    }

    public void registerUser(String name){
        System.out.println("Registered User : " + name);
        ns.sendNotification("Registered User : " + name):
    }
}

public class Main{
    public static void main(String[] args){
        // Dependecy Created
        NotificationService ns = new EmailNotification();

        // Depenedecy Created
        // Email Notification Will be Sent!
        User user = new User(ns);
    }
}
```

## Symptomns To Use DI :

- Clases use new(keyword) for internal collborators
- Unable to mock services during test
- Adding new feature break old code
- Too many if/switch for service type
