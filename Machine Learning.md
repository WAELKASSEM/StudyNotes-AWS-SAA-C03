* Amazon #Rekognition :  Detect objects, people, text, scenes in images and videos using ML. Facial analysis and facial search to do user verification, people counting.
* Amazon #Transcribe : Automatically convert speech to text.  Automatically remove Personally Identifiable Information (PII) using Redaction.
* Amazon #Polly : Text to audio.
	* Generate speech from plain text or from documents marked up with Speech Synthesis Markup Language (SSML) – enables more customization
* Amazon #Translate.
* Amazon #Lex : Speech to text but for commands.
* Amazon #Connect : Contact Center
* Amazon #Comprehend : NLP
	* Amazon Comprehend #Medical :  Uses NLP to detect Protected Health Information (PHI)
* Amazon #SageMaker : Fully managed service for developers / data scientists to build ML models
* Amazon #Kendra :  Fully managed document search service powered by Machine Learning.
	* Accepts data from external sources like google drive and salesforce.
* Amazon #Personalize : Fully managed ML-service to build apps with real-time personalized recommendations.
* Amazon #Textract : Automatically extracts text, handwriting, and data from any scanned documents using AI and ML.
* Amazon #Macie is a fully managed data security and data privacy service that uses machine learning and pattern matching to discover and protect your sensitive data in AWS, PII (personally identifiable information (PII))
* #Forecast : time-series forecast
* #FraudDetector : fraud detection, especially fraudulent transactions
* #Detective is a fully managed service that helps you analyze and investigate security data to quickly identify the root cause of security findings or suspicious activities in your AWS environment.


# Textract
* Synchronous and asynchronous operations
* Synchronous => 1 Page Documents
* Asynchronous => 1 to many pages documents
* Block Types : "WORD", "LINE" , "PAGE"
* Each Block contains a relationships arrays : If block is "LINE" then, Relationships of type "Child" is an array of "WORD" in this line.
* 