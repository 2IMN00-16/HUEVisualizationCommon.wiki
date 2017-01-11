Documentation for the common part of the HUEVisualization. The classes defined in this project are to be used by the actual HUEVisualizer as well as the Android application. 

The basic workings of it is that the settings contain a bunch of commands that lead to actions being executed. The commands are to be executed when an event occurs. For a definition of actions see [issue 5](https://github.com/2IMN00-16/HUEVisualizationCommon/issues/5). For a definition of events see [issue 4](https://github.com/2IMN00-16/HUEVisualizationCommon/issues/4). 

### Firing events
The HUEVisualizer should fire events based on a grasp script. Events define which other events they reference. Additionally, they indicated for a given event whether they fire if the given task is fired. Using these two methods it should be possible to define chains of events. This is how I envision it working:
When the visualizer moves over the Grasp Script it creates events and fires them. It checks its chains of events what events would be fired by this event. Then those events are taken, and the same check is done. This brings us to Commands eventually. To make this more efficient, it would be useful, I think, to have `HashMap<Event,Set<Fireable>> map`. 
Note for the next part that `Fireable` is extended by `Event` and `Command`. 

Suppose we have an event `e` that is contained in the mapping. We say `ce = {e}`. Take `c = map.get(e)`. Split `c` into `ce` and `cc` such that `ce` contains all `f : c | f instanceof Event` and `cc` contains all `f : c | f instanceof Command`. While `|ce| > 0`, repeat the previous step. This increases `cc`. eventually take all `command : cc` and perform the action contained in the command. Beware of loops. As long as Events are defined following the contracts loops shouldn't be an issue. Otherwise keep track of all explored events to prevent loops. 

If an Event `e`doesn't exist in that mapping yet, take all events `e'' : map.values` such that `e''.isFiredBy(e)`. Put all `e''` into `c`. Then `map.put(e, c)`. Continue with the previous situation, as `e->c` is now contained in the mapping.  

### Performing actions
The HUEVisualizer should also turn Actions into an actual request to do something with a light. From the [description of actions](https://github.com/2IMN00-16/HUEVisualizationCommon/issues/4) this should be relatively straightforward, except for the communication part. 