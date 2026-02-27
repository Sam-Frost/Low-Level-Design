# Strategy Pattern

### Definition : defines a family of algorithm, put each of them in a seperacte class, and makes their object interchangble

```java

// Using interface to make sure objects are interchangeable
interface MatchingStrategy {
    public void match(String location);
}

// Each concrete class represents an algorithm
public class SurgeMatching implements MatchingStrategy {

    @Override
    public void match(String location){
        System.out.println("Surge Price Matching for location : " + location);
    }

}

// Each concrete class represents an algorithm
public class NormalMatching implements MatchingStrategy {

    @Override
    public void match(String location){
        System.out.println("Normal Price Matching for location : " + location);
    }

}


public class RideMatchingService {

    private MatchingStrategy matchingStrategy;

    public RideMatchingService(MatchingStrategy matchingStrategy){
        this.matchingStrategy = matchingStrategy;
    }

    public void setMatchingStrategy(MatchingStrategy matchingStrategy){
          this.matchingStrategy = matchingStrategy;
    }

    public void matchRide(String location){
        matchingStrategy.match(location);
    }
}

public class Main {
    public static void main(String[] args){

        RideMatchingService rideMatchingService = new RideMatchingService(new NormalMatching());
        rideMatchingService.match("Delhi");

        // Strategy didn't work, swap

        rideMatchingService.setMatchingStrategy(new SurgeMatching());
        rideMatchingService.match("Delhi");

    }
}
```

## When to Use :

- You have multi-interchangle algos
- Want to follow OCP
- Avoid if else/ switch
- Isolate unit testing behaviour
- Select behvaiour at runtime

## Cons :

- Can to lead to many small classes
- Client must know about all available straegies
- Overheada of using interfaces
- Sightly more complex
