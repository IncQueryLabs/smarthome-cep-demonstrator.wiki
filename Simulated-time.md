# Simulated time
HomeIO use simulated time, so the time in HomeIO can be speeded up. To handle this, this Drools integration uses a [session clock](https://github.com/IncQueryLabs/smarthome-cep-demonstrator/blob/master/runtime/com.incquerylabs.smarthome.eventbus.ruleengine.droolshomeio/src/main/java/com/incquerylabs/smarthome/eventbus/ruleengine/droolshomeio/HomeioSessionClock.java) instead of the real time clock. This session clock advances time in the rule engine based on the time in the HomeIO and the time scale. 

It has methods to handle when a new HomeIO time update is received: 

```java
public void newHomeioTime(Item homeioDate)
```

And to set the actual time scale:

```java
public void setTimeScale(Item timeScaleItem)
```

The time can be advanced:

```java
public void advanceClock()
```

This method is called before every event or fact insertion into the rule engine, and provides access for getting the actual HomeIO time for its owner, Drools event bus client. It uses this time to set the events time stamp.

```java
public long getHomeioTime()
```

The return parameter is the HomeIO time in milliseconds since the _Unix epoch_.

Attributes:

```java
// The HomeIO time scale
private float timeScale = 1;
    
// Used for the time underestimation
private float timeSlowerFactor = 0.9f;
    
// The last updated HomeIO time value
private Date lastHomeioTime = null;
    
// The real time, when the session clock was last advanced
private Date realTimeAtLastAdvance = null;
    
// The total advance of time in the session clock, 
// since the last HomeIO time update. When an update is received,
// its value changes back to 0
private long advancedTimeSinceHomeioTimeUpdated = 0;
    
// The Drools session clock. Can be used to advance time in Drools
private final SessionPseudoClock droolsSessionClock;
```

Helper methods:

```java
private long elapsedTimeInHomeio(Date newHomeioTime) {
    return newHomeioTime.getTime() - lastHomeioTime.getTime();
}
```

```java
private long elapsedRealTimeSinceLastAdvance(Date realTime) {
    return realTime.getTime() - realTimeAtLastAdvance.getTime();
}
```

```java
private long getElapsedTimeSinceLastAdvance() {
    long elapsedTime = 0;
    if (lastHomeioTime != null && realTimeAtLastAdvance != null) {
        Date realTime = new Date();
        elapsedTime = (long) (
                elapsedRealTimeSinceLastAdvance(realTime)
                * timeScale 
                * timeSlowerFactor);
        realTimeAtLastAdvance = realTime;
        advancedTimeSinceHomeioTimeUpdated += elapsedTime;
    }
    return elapsedTime;
}
```

The algorithm:

```java
public void advanceClock() {
    clock.advanceTime(
            getElapsedTimeSinceLastAdvance(),
            TimeUnit.MILLISECONDS);
}
```

```java
public void newHomeioTime(Date newHomeioTime) {
    Date realTime = new Date();
    if (lastHomeioTime != null) {
        //Because of the underestimation,
        //the Drools time has advanced with less
        //than in HomeIO, so we advance the session clock,
        //to catch up with HomeIO time
        droolsSessionClock.advanceTime(
                elapsedTimeInHomeio(newHomeioTime) 
                - advancedTimeSinceHomeioTimeUpdated,
                TimeUnit.MILLISECONDS);
    }

    lastHomeioTime = newHomeioTime;
    realTimeAtLastAdvance = realTime;
    advancedTimeSinceHomeioTimeUpdated = 0;
}
```

```java
public long getHomeioTime() {
    if (lastHomeioTime != null) {
        return lastHomeioTime.getTime() 
                + advancedTimeSinceHomeioTimeUpdated;
    }
    return 0;
}
```