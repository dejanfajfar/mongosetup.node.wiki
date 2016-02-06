# Clash of two worlds

Mongodb is nice and cool but there are still some question to which the answers I find lacking. One of those is the never-ending debate how to setup a schemaless database. 

Some would say that there is no setup required and that the application itself should take care that the database is _prepared_. I belong to the other side of the debate. I __firmly believe__ that there should be some deployment step that prepared the database for use by the application.

Why?

1. The application logic complexity drops because you do not have to check if the some prerequisites are met. You just assume they are.
1. The process becomes repeatable.
1. Lower environment entropy

Now lets spend a few words on each of those points.

## Simpler application logic

In the case of creating a collection on the fly I do see that this is a de facto inline method of the mongodb connector. But things get interesting when you want to create an index or correct existing data. 

Do we really want to check for the existence of an index every time we insert/update/delete an document? This is only one example and many more could be found.

## Process repetition

![scripting vs manual execution](https://lh3.googleusercontent.com/-0mb8ktQfQjE/TwU72nysQaI/AAAAAAAAI1g/EVOnQXhQsuM/w506-h361/geeks-vs-nongeeks-repetitive-tasks.png)

Visible on the image above is a comparison between automated/scripted task execution and manual task execution. 

The moral of the story is quite simple that a single manual task repetition is faster than scripting the task execution but if you have to repeat the task, the cost of repetition stays constant if manually executed and goes against 0 for scripted execution.

The extra time put into writing the deployment scrip will pay for itself after the first cluster deployment. On the other hand if we would setup a mongodb cluster by hand we would introduce a delta between the servers because a small step gets forgotten. Even worse would be situation if with the inline setup through the application. In the last scenario we could not say which state which server has.

## Lower environment entropy

Because we can easily initialize and __update__ the required database. Differences between environments become smaller and easier to avoid. 

No more time spend searching for the little difference in environment setup that causes major problems. If something does not work and you can not fix it in 5 minutes then just reinitialize the whole thing.

# Do what you want to do!

Do what you want, not what you have to.

I believe that the minutes spend developing my idea should be spend developing my idea and not getting _stuff_ running.

If I can get to the interesting part of development faster then that is what I want to do!