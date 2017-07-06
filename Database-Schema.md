# Schema
Here is the schema of the complete dataset of reviews and metrics.

![eer](https://github.com/sealuzh/user_quality/blob/master/images/eer.png)

# Details of the Tables
Here we introduce the fields of each table.

### Apk
This table contains the list of all the apks that we have analyzed with several other data, e.g. the package name and the category of the apk.

|  PK/FK | Field Name  | Description   |
|---|---|---|
| Foreign Key  | id  | The unique id for the apk |
|   | package_name  | The package name for the apk on the Google Play Store  |
|   | category | The category of the apk  |
|   | version_code | The version code of the apk  |
|   | release_date | The release date of the apk |
|   | count | The number of reviews mined for the apk |

### Smell
This table reports a list of bad smells detected and computed with the Paprika tool. For more details about the obtained metrics, refer to the [code smells page](https://github.com/sealuzh/user_quality/wiki/Code-Smells).

|  PK/FK | Field Name  | Description   |
|---|---|---|
| Foreign Key  | id  | The unique id for the apk |
| | BLOB | Value of Blob Class smell |
| | LM | Value of the Long Method smell |
| | SAK | Value of the Swiss Army Knife smell |
| | CC | Value of the Complex Class smell |
| | IGS | Value of the Internal Getter/Setter smell |
| | MIM | Value of the Member Ignoring Method smell |
| | NLMR | Value of the No Low Memory Resolver smell |
| | LIC | Value of the Leaking Inner Class smell |

### Review
This table contains all the extracted reviews. Each reviews is identified by a unique id, has a review text, a posting date, the rating as a number from 1 to 5. Furthermore, each review is linked to a specific apk version.

|  PK/FK | Field Name  | Description   |
|---|---|---|
| Primary Key | review_id  | The review unique id |
|   | package_name  | The package name for the apk on the Google Play Store  |
|   | review_content  | The text of the review |
|   | review_Date  | The posting date of the review |
|   | start_rating  | The rating of the review expressed in number of starts  |
| Foreign Key  | app_version  | The id of the correspondent apk version|

### Sentence
This table contains the atomic sentences extracted by the overall set of mined reviews. Each sentence refer to a specific review and is assigned to an intention and to a topic.

|  PK/FK | Field Name  | Description   |
|---|---|---|
| Foreign Key  | id  | The id of the review to which the sentence belongs |
|   | review  | The text of the sentence  |
|   | category | The intention of the sentence  |
|   | topic | The topic discussed in the sentence  |

### Code Metrics

This table reports a list of metrics. More in detail, we can distinguish between Dimensional Metrics, Complexity Metrics, Object-Oriented Metrics and Android-Oriented Metrics.

|  PK/FK | Field Name  | Description   |
|---|---|---|
| Primary Key  | id  | A unique id for an apk |
|   | NBI | Number of Byte-Code Instructions  |
|   | NOC | Number of Classes |
|   | NOM | Number of Methods   |
|   | IPM  |  Instructions per Method |
|   | CC | Cyclomatic Complexity  |
|   | WMC   |  Weighted Methods per Class |
|   |  NOCH | Number of Children   |
|   | DIT  | Depth of Inheritance Tree   |
|   | LCOM | Lack of Cohesion in Methods   |
|   | CBO  | Coupling Between Objects  |
|   | PPIV  | Percent Public Instance Variables  |
|   | APD  | Access to Public Data   |
|   | BSMC  | Bad Smell Method Calls   |
|   | WKL  | WakeLocks with no timeout   |
|   | LOCL  | Number of Location Listener   |
|   | GPS  | Number of GPS Uses  |
|   | NTO  | Network Timeouts  |
|   | NET  | Networking   |
|   | I/O  | File I/O   |
|   | SQL  | SQLite  |
|   | BMAP  | Bitmaps   |

### User Metrics

This table lists all the user metrics computed for each available apk. In particular, we are able to provide the total number of occurrences for each intention (i.e., Feature Request, Problem Discovery, Information Giving and Information Seeking) and the topics discussed by each sentence.

|  PK/FK | Field Name  | Description   |
|---|---|---|
| Primary Key  | id  | A unique id for an apk |
|   | total_reviews | The total number of reviews collected for each apk   |
|   | total_sentences  | The total number of sentences for each apk   |
|   | average_rating  | The average rating amongst the collected reviews   |
|   | feature_requests | Number of sentences which have been classified as Feature Requests   |
|   | %_feature_requests | Percentage of sentences which have been classified as Feature Request over the total for an apk   |
|   | problem_discoveries | Number of sentences which have been classified as Problem Discoveries   |
|   | %_problem_discoveries | Percentage of sentences which have been classified as Problem Discoveries over the total for an apk   |
|   | information_seeking | Number of sentences which have been classified as Information Seeking   |
|   | %_information_seeking | Percentage of sentences which have been classified as Information Seeking over the total for an apk   |
|   | information_giving | Number of sentences which have been classified as Information Giving   |
|   | %_information_giving | Percentage of sentences which have been classified as Information Giving over the total for an apk   |
|   | other intention  | Number of sentences without any intention associated   |
|   | App | Number of sentences which have been classified as talking about App  |
|   | GUI  | Number of sentences which have been classified as talking about GUI  |
|   | Contents  | Number of sentences which have been classified as talking about Contents  |
|   | Download  | Number of sentences which have been classified as talking about Downloads  |
|   | Company  | Number of sentences which have been classified as talking about Company  |
|   | Feature/Functionality | Number of sentences which have been classified as talking about Feature/Functionality  |
|   | Improvement  | Number of sentences which have been classified as talking about Improvement  |
|   | Pricing  | Number of sentences which have been classified as talking about Pricing  |
|   | Resources  | Number of sentences which have been classified as talking about Resources  |
|   | Update/Version  | Number of sentences which have been classified as talking about Update/Version  |
|   | Model  | Number of sentences which have been classified as talking about Model  |
|   | Security  | Number of sentences which have been classified as talking about Security   |
|   | Other_topic  | Number of sentences which have not been assigned to a specific topic  |

# CSV format

It is worth to notice that our dataset is also available in [CSV format](https://github.com/sealuzh/user_quality/tree/master/csv_files).
