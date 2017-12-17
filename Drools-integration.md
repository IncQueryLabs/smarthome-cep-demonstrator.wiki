# Extended event bus events

![](https://i.imgur.com/LbEdGHV.png)

The _ItemEvent_ interface is implemented by every event.

![](https://i.imgur.com/312NlcH.png)

![](https://i.imgur.com/rz2hvYN.png)

![](https://i.imgur.com/pKQOA58.png)

_GroupItemStateChangedEvent_ extends _ItemStateChangedEvent_.

![](https://i.imgur.com/8qcMdkq.png)

![](https://i.imgur.com/XMV5s8u.png)

![](https://i.imgur.com/xdGcm80.png)

The Item object cannot be acquired here because it has already been removed.

![](https://i.imgur.com/YTWMgjj.png)

The old Item object can neither be acquired here.

# HomeIO session clock

The simulated time is handled by the _HomeioSessionClock_ in the _com.incquerylabs.smarthome.eventbus.ruleengine.droolshomeio_ package. Its task is to advance the Drool’s session clock based on the HomeIO time, time scale, and its prediction.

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

This method is called before every event or fact insertion into the rule engine.

It provides an access for getting the HomeIO time for its owner, Drools event bus client. It uses this time to log events based on HomeIO time stamps.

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

# Helper classes on the event bus for Drools resource loading

```java
public interface IRuleLoader {
    public List<DrlConfiguration> getDrls();
    public List<DtableConfiguration> getDtables();
    public List<RuleTemplateConfiguration> getRuleTemplates();
}

public class DrlConfiguration {
	protected final InputStream drl;
	protected final String path;
	// ... Constructor + getters
}

public class DtableConfiguration {
	protected final InputStream dtable;
	protected final String path;
// ... Constructor + getters
}

public class RuleTemplateConfiguration {
	// Data table
	protected final InputStream templateData;
	protected final String path;
	protected final String worksheetName;

	// Parameters where the data starts in the table
	protected final int startRow;
	protected final int startColumn;
	
	// The template data can be applied on many template rules
	protected final List<DrlConfiguration> templateRules;
// ... Constructor + getters
}
```