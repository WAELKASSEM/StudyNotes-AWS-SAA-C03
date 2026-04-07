Simple Queuing Service.

---
#Sqs #Sqs-Standard #SqsFifo

---

### SQS Standard

* best-effort to preserve order, 
- no-deduplication, message is delivered at least-once.

---

### SQS FIFO

* Queue name ends with .fifo
* Order of messages with the same **MessageGroupId** is preserved
* supports two deduplication mechanisms : 
	* content based deduplication : using SHA256
	* Manual deduplication : set MessageDeduplicationId on API call
* Limited throughput: 300 msg/s without batching, 3000 msg/s with
```python
#batch send is sending multiple entries together
response = sqs.send_message_batch(
    QueueUrl=queue_url,
    Entries=entries
)
```

---

### Common Features

* Max-Message-Size is 256kb
- The message is persisted in SQS until a consumer deletes it. Or until the retention period is exceeded (1 minute < default 4 days< 14 days).
- When a message is delivered to a consumer: The message is **hidden (not deleted)** for a **visibility-timeout** (default 30 seconds). If the consumer needs more time to process the message, it can call:  **ChangeMessageVisibility**
- SQS security is policy based , has the same Access Policies as S3
- Supports **Long Polling** : When a consumer requests messages from the queue, it can optionally “wait” for messages to arrive if there are none in the queue. You can set the **WaitTimeSeconds** queue parameter -it's a queue level parameter, not a consumer level parameter, the same for all consumers-
-  **QueueLength** can be a #CloudFront  alarm

---
