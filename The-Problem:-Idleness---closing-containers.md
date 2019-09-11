We need to close containers and free local storage at some point.

**How to know if a container/service is idle?**

Can this only be determined on application level? (How would the docker know?)

How can we have a consistent way of asking a container for idleness? (The idleness being determined by the service itself).

Something analogous to healthcheck mechanism?

No, none of the above. See slide with results.

This is tighly linked with logout discussion!
1. Step 1: Force container shutdown on logout, and clean up exited containers    NO, because Jupyter DIVA can have long running jobs! What if the users do not logout (which is likely to be the common case)?
1. Step 2: Close after 7 or 10 days, counted by the dashboard, since last click from dashboard to service!
 * Problem: Without a reliable measure of inactivity/idleness, we might kill it while the user is working – not too nice. 
 * Problem at DKRZ: With reboots every Monday morning, no container will ever run for more than 7 days?? Or does the reboot not reset the time??

_**HOW TO WARN THE USER??**_
* Show a warning in the dashboard? ((But will people check the dashboard?))  POPUP when they open the service!
* Show a warning in the service itself? How? ((And how to make service developers to show the warning?)) - this would be nice, but hard to implement, so we leave it for later!
* How? Kill-script on the docker host, cronjob, goes over all containers, kills all containers that have age > 7 days ((maybe first only stop it, rename it, then kill a week later). Do this at 4 in the morning, so at least we minimize people working at that very moment, in case they did not read the warning.

[Idea: Let the users define for how much time they want the containers?]

Idea: Destroy and create at every login: NO! Users might have a long running job and check it from various devices or even browsers!

Idea: A little API that provides for every user the time-left per service. Each service can display it or not. The dashboard must display it.

_**NOTE: THE HOME DIR SHOULD BE THE SYNCED DIR! SO IF A CONTAINER IS KILLED, AT LEAST THE NOTEBOOK FILE IS STILL THERE AND THE RESULTS.**_

Decisions (… difficult birth…): Container are killed after 10 days, at four in the morning (system time of the docker host). 

## OPTION A:
**Every time a user enters a service from dashboard, the counter is reset to 10.**
This information has to be stored in the user db at the dashboard.
We need a service that the dashboard can call to kill a container. Possible: Dashboard calls JupyterHub API and asks to delete. Dashboard knows: The URL of the JupyterHub, username.  It will have to store  the days for each service. (ALSO: THE LOCAL STORAGE NEEDS TO BE REMOVED IN THE SAME MOMENT!!! BUT AFTER RSYNC SO WE DONT DELETE THE MASTER COPY!)

Candy: Send an email some days before deleting.

Super-Candy: Have a direct link to the service (dashboard.de/diva), instead of login and click.

At container /service startup, the user is warned about this period. Popup! Only after closing the popup, the user gets lead to the new tab!

DASHBOARD: Writes into the dashboard database!

**CRONJOB on VMS: Reads from dashboard database and does the killing!**

## OPTION B:

No resetting of the container.

All users are always sent to the same site, so we don‘t have to synchronize the container killing with the assigning-user-
to-new-site.

At container /service startup, the user is warned about this period. Popup!

We will try to realize option A as first priority!
