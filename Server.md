# Server
## Development
### Flask app
Can run the server for development as a flask server OR use gunicorn (or an alternative WSGI server such as an Apache server in windfows)
### Gunicorn
WSGI server for linux.
<br>
Server gets bound to 0.0.0.0:[port number]
<br>
Routes in the client side code tts.js and worker.js need to be set to localhost (127.0.0.1:[port number]) for development

## Deployment
For this project the server is deployed in a debian linux environment on a google cloud compute engine VM instance.<br>
**Gunicorn** WSGI server is used.
<br>
The servers (TTS server and Cleanup server) are manages by **Supervisord** which is setup to start them when the VM instance starts or is reset, and to restart the server if it closes.

## Server files
**main.py** - contains the server code, routs and helper functions for lyricgen and voice synthesis.

**cleanup.py** - contains the server code, and function to keep the output directory clean by removing folders and directories that are more than 10 minutes old.

**storage.py** - contains the code to store files to the aiml google bucket used in main.py

**synthesize.py** - contain voice synthesis code from - https://github.com/BenAAndrew/Voice-Cloning-App

# Server Functions and Routes
___


### Lyricgen Functions (from original lyricgen code):
**findSubsets()**<br>
**encodeInput()**<br>
**thread_functoin()**<br>
**run_model_thread()**<br>
**run_model()**<br>
**generate_lyrics()**<br>
___
### Lyricgen Routes:
**/generate**<br>METHOD = POST<br>
INPUT: Name of model to use for text generation, keywords to use in text generation<br>
OUTPUT: Generated Text
___

### Voice synthesis functions<br>

**expandContractions()**<br>
The voice synthesis model struggles and fails on some contractions. This function expands all english contractions found.

INPUT: text<br>
OUTPUT: text with english contractons expanded

**changeLineWordLength(text,minimum)**<br>
Loops forward from the first line and appends lines together so that lines from the start are greater than the minimum if possible.

Currently does not look backwards at all so if the last line is less than the minimum it will NOT get appended to the previous line.

INPUT: block of text, lines are separated by \n<br>
OUTPUT: block of text, each line to have a word length of at least the minimum, lines separated by \n

**extractKeywords(sentence)**<br>
A Rake technique is used to remove all stop words from a sentence and extract the keywords.

INPUT: string respresenting a sentence<br>
OUTPUT: string of keywords
___
### Voice Synthesis Routes

**/synthesis**<br>
METHOD = POST<br>

A text block is separated into lines and each line is synthesised to a wav file. Each wav file is stored into the aiml google bucket.


INPUT: text block with lines separated by '\n'<br>
OUTPUT: synthesises voice for each line and saves them to a file.
<br>* *On success client then plays files to user.*
<br>* *On failure the client is sent the line that failed and the entire text block.*

**/kwGoogleAus**<br>
METHOD = GET<br>

Pytrends is used to access popular keywords on Google from Australia.<br>
INPUT: None. Called by keyword generation in the client. <br>
OUTPUT: keywords

**/kwGoogleUSA**<br>
METHOD = GET<br>

Pytrends is used to access popular keywords on Google from USA.<br>
INPUT: None. Called by keyword generation in the client. <br>
OUTPUT: keywords

**/kwRedditNewsHot**<br>
METHOD = GET<br>

SUBREDDIT = News

Uses PRAW to access popular topics from Reddit subreddits.<br>
Topic headings are passed through *extractKeywords()* before being returned to the calling function.

INPUT: None. Called by keyword generation in the client. <br>
OUTPUT: keywords extracted from Reddit Subreddit topic


**/kwRedditNewsNew**<br>
METHOD = GET<br>

SUBREDDIT = News

Uses PRAW to access popular topics from Reddit subreddits.<br>
Topic headings are passed through *extractKeywords()* before being returned to the calling function.

INPUT: None. Called by keyword generation in the client. <br>
OUTPUT: keywords extracted from Reddit Subreddit topic

**/kwRedditFunnyNew**<br>
METHOD = GET<br>

Uses PRAW to access popular topics from Reddit subreddits.<br>
Topic headings are passed through *extractKeywords()* before being returned to the calling function.

SUBREDDIT = Funny

INPUT: None. Called by keyword generation in the client. <br>
OUTPUT: keywords extracted from Reddit Subreddit topic

**/kwRedditFunnyNew**<br>
METHOD = GET<br>

Uses PRAW to access popular topics from Reddit subreddits.<br>
Topic headings are passed through *extractKeywords()* before being returned to the calling function.

SUBREDDIT = Funny

INPUT: None. Called by keyword generation in the client. <br>
OUTPUT: keywords extracted from Reddit Subreddit topic
___