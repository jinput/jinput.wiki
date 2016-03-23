As of version 2 of JInput we also have event queues, this means that whilst you must still [[poll|Code-Example]] the devices, you don't have to read everything every poll, by using the event queues you can get just the changed components.

``` java
      while(true) {
         Controller[] controllers = ControllerEnvironment.getDefaultEnvironment().getControllers();
         if(controllers.length==0) {
            System.out.println("Found no controllers.");
            System.exit(0);
         }
         
         for(int i=0;i<controllers.length;i++) {
            controllers[i].poll();
```

Everything up to here is not new.
Now we get hold of the event queue for this device.

``` java
            EventQueue queue = controllers[i].getEventQueue();
```

Create an event object to pass down to get populated with the information. The underlying system may not hold the data in a JInput friendly way, so it only gets converted when asked for.

``` java

            Event event = new Event();
```

Now we read from the queue until it's empty. The 3 main things from the event are a time stamp (it's in nanos, so it should be accurate, but only relative to other events. It's purpose is for knowing the order events happened in. Then we can get the component that this event relates to, and the new value.

``` java
            while(queue.getNextEvent(event)) {
               StringBuffer buffer = new StringBuffer(controllers[i].getName());
               buffer.append(" at ");
               buffer.append(event.getNanos()).append(", ");
               Component comp = event.getComponent();
               buffer.append(comp.getName()).append(" changed to ");
               float value = event.getValue(); 
               if(comp.isAnalog()) {
                  buffer.append(value);
               } else {
                  if(value==1.0f) {
                     buffer.append("On");
                  } else {
                     buffer.append("Off");
                  }
               }
               System.out.println(buffer.toString());
            }
         }
         
         try {
            Thread.sleep(20);
         } catch (InterruptedException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
         }
      }
```