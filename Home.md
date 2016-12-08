Welcome to the pubsub wiki!


This is a simple implementation of a miniQ class which can support multiple publishers and subscribers writing and reading to multiple queues.

Messages are currently stored in Mysql, to illustrate the example. For a production version, in memory data stores like Redis PUB-SUB will be more suited.


In the bootstrap.php, you would need to change the MYSQL variables are per your DB settings.

miniQ sends a message to a subscriber via polling, and this message is not sent to any other subscriber.
If a subscriber does not acknowledge the message in 1 minute ( configable in bootstrap.php) it will be considered as not received and sent to the next subscriber poll.

