Simple Notification Service

---
#Sns #Sns-Fifo

---
### Features

* One publisher sends a message to a topic . All subscribers to this topic receive all the messages.
* Two types of publishing :
	* Topic Publish using SDK : Create a topic , then send messages to it.
	* Direct Publish for mobile apps :  
		* Create a platform application
		* Create a platform endpoint
		* Publish to the Platform Endpoint
* SNS security is policy based , has the same Access Policies as S3
* SNS can publish notifications cross regions.
* **SNS FIFO** topic same as SQS FIFO
* Filter Policy : to filter messages sent to a receiver regarding a certain topic . Written in JSON. Applied to the **Subscription Object** not the topic nor the subscriber.
```python
sub_response = sns_client.subscribe(
    TopicArn=topic_arn,
    Protocol='sqs',
    Endpoint=queue_arn
)
subscription_arn = sub_response['SubscriptionArn']
print("Subscribed queue to topic:", subscription_arn)

# Step 5: Apply Filter Policy
filter_policy = {
    "eventType": ["order_placed", "order_cancelled"]
}

sns_client.set_subscription_attributes(
    SubscriptionArn=subscription_arn,
    AttributeName='FilterPolicy',
    AttributeValue=json.dumps(filter_policy)
)
```
---
### Notes
* Fan Out : publish notifications to many SQS queues