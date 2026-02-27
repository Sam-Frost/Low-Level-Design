# DIP

## Definition :

- High level modules should not depend on low level module
- Both should depend on abstraction
- Abstraction should not depend on details
- Details should depend on abstraction

## Benefits :

- Loose Coupling
- Testability
- Exentsibility

```java
// Not following Depndency Inversion
public class EmailService {

     public void send(String message){
       System.out.println("Sending email message : "message);
    }
}

// High Level Module tightly coupled with Low Level Email Service
public class NotificationService {

    public EmailService emailService = new EmailService();

    public void sendNotification(String message){
        emailService.send(message);
    }

}

// Abstraction for low/high level module to depend on
interface MessageService {
    public void send(String message);
}

// Low Level implementation 1 depending on interface
public class EmailService implements MessageService{
    public void send(String message){
       System.out.println("Sending email message : " + message);
    }
}

// Low Level implementation 2 depending on interface
public class SmsService implements MessageService{
    public void send(String message){
       System.out.println("Sending sms message : " + message);
    }
}

// High Level Module depending on interface
public class NotificationService {
    private MessageService messageService;

    public NotificationService(MessageService messageService){
        this.messageService = messageService;
    }

    public void sendNotification(String message){
        messageService.send(message);
    }
}

public class Main {
    public static void main(String[] args) {

        NotificationService notificationService =
                new NotificationService(new EmailService());

        notificationService.sendNotification("Hello User");
    }
}
```
