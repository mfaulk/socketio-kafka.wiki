
# socketio-kafka
Uses Socket.io to push Kafka messages to clients. Based on [the socket.io chat example](http://socket.io/get-started/chat/)


# Notes

kafka-node consumer.addTopics can throw errors if the added topics don't exist yet. Using producer.createTopics to first create topics is an ok workaround.

