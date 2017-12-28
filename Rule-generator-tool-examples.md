# Light for motion rule

This example shows an automation rule, to turn on the light (A_Ligths) when the motion detector detects motion (A_Motion_Detector), and the brightness sensor detects darkness (A_Brightness_Sensor).

![](https://github.com/IncQueryLabs/smarthome-cep-demonstrator/wiki/images/RuleGeneratorLightForMotionRule.png)

The Drools rule generated from this:

```
package genrules

rule "Rule_1"
    when 
         Item( name == "A_Lights" )
         
         Item( name == "A_Brightness_Sensor", state == DARKNESS )
         
         ItemStateChangedEvent( 
         ( name == "A_Motion_Detector" && newState == MOTION )
         )
         
     then
        openhab.postCommand("A_Lights", ON);
end
```

# Light switch rule
This example shows an automation rule, to switch a light with multiple connected push switches.

![](https://github.com/IncQueryLabs/smarthome-cep-demonstrator/wiki/images/RuleGeneratorLightSwitchRule.png)

The Drools rule generated from this:

```
package genrules

rule "Rule_2"
    when 
         Item( name == "A_Lights", $itemState1 : state )
         
         
         ItemStateChangedEvent( 
         ( name == "A_Light_Switch_1" && newState == PRESSED ) || 
         ( name == "A_Light_Switch_2" && newState == PRESSED ) || 
         ( name == "A_Light_Switch_3" && newState == PRESSED )
         )
         
     then
        if($itemState1 == ON) {
            openhab.postCommand("A_Lights", OFF);
        } else {
        	openhab.postCommand("A_Lights", ON);
        }
end
```

# Roller shades functionality rules

These examples show automation rules for the roller shade functionality.

![](https://github.com/IncQueryLabs/smarthome-cep-demonstrator/wiki/images/RollerShadesDiagram.png)

Reminder about the roller shades motors handling for the switch.

For every state transition of the above diagram, a different automation rule is created with this tool. When I manually created the rules for this roller shades with Drools, I could merge the two rule for the up press, however, that is not available here.

An example of one of the four automation rules, when the switch is pressed up, and the Down motor is off, we turn on the Up motor:

![](https://github.com/IncQueryLabs/smarthome-cep-demonstrator/wiki/images/RuleGeneratorRollerShadesOnRule.png)

The Drools rule generated from this:

```
package genrules

rule "Rule_3"
    when 
         Item( name == "A_Roller_Shades_1_Up" )
         
         Item( name == "A_Roller_Shades_1_Down", state == OFF )
         
         ItemStateChangedEvent( 
         ( name == "A_Up_Down_Switch_1_Up" && newState == PRESSED ) || 
         ( name == "A_Up_Down_Switch_2_Up" && newState == PRESSED ) || 
         ( name == "A_Up_Down_Switch_3_Up" && newState == PRESSED )
         )
         
     then
        openhab.postCommand("A_Roller_Shades_1_Up", ON);
end
```

An example automation rule to turn of the Up motor when fully open:

![](https://github.com/IncQueryLabs/smarthome-cep-demonstrator/wiki/images/RuleGeneratorRollerShadesOffRule.png)

The Drools rule generated from this:

```
package genrules

rule "Rule_4"
    when 
         Item( name == "A_Roller_Shades_1_Up" )
         
         Item( name == "A_Roller_Shades_1_Up", state == ON )
         
         ItemStateChangedEvent( 
         ( name == "A_Roller_Shades_Openness" && newState == HUNDRED )
         )
         
     then
        openhab.postCommand("A_Roller_Shades_1_Up", OFF);
end
```