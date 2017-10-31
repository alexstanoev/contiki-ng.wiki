TODO should show simple main examples that loop, and do something periodically and/or wait for event, e.g. maybe inspired from section 2 of http://www.simonduquennoy.net/resources/contiki-tutorial.pdf

## The e-timer
The etimer will post an event when the timer is expiring. Since it posts and event you will
need to have a process around it to handle the event.


    PROCESS_THREAD(etimer_process, ev, data)
    {
      static struct etimer et;
      PROCESS_BEGIN();

      /* set timer to expire after 5 seconds */
      etimer_set(&et, CLOCK_SECOND * 5);
      while(1) {
        PROCESS_WAIT_EVENT(); /* Same thing as PROCESS_YIELD */
        if(etimer_expired(&et)) {
          /* Do the work here and restart timer to get it periodic !!! */
          printf("etimer expired.\"); 
          etimer_restart(&et);
        }
      }
      PROCESS_END();
    }

## The ctimer 
The ctimer is very similar to the e-timer but instead of posting an event it will call a callback
function. This means that there is no need to set-up a process.

