![Image of the Voice of Laurie Anderson](https://github.com/Sturok/aimlartLyricGenTTS/blob/main/images/LyricgenTTS.png)

The main TTS server is setup to serve ./templates/tts.html when the site is visited.<br>
/static/tts.js - The UI functions, helper functions and XHR requests.<br>
/static/worker.js - A copy of the keyword generation and text generation requests/functions<br>
/static/myQueue.js - A queue data structure
___
## User Interface

The user interface is separated into 3 main regions:
1. The title with 2x picture of Laurie Anderson and a central text area. This central text area provides information to the user as to what the app is doing and also provides the user with the generated text as it is read out to them.
  ___
2. The "Keywords used" area updates and shows the user the keywords used to generate text.<br>
   A 'v' button can be used to toggle the visibility of this section
___
3. The colored boxes contain the controls.<br><br>
The left box contains
   -  keywords selection (from an automated source, or choose your own)
   -  a text entry field which is enabled if you select to enter your own keywords
   - Go button which starts the text generatoin and voice synthesis process after keywords are chosen.<br><br>The right box contains automation controls
   - "Start Automation" - this locks the left controls and starts a continuous cycle of text generation and voice synthesis
   - "Stop Automation" - this stops automation and refreshes the browser to stop the playing audio
  
        A 'v' button can be used to toggle the visibility of this section
___
## User Interface Function calls

**hideKeywords()**<br>
This hides the Keywords UI section

**hideControls()**<br>
This hides the Controls UI section<br><br>
            

**clickGoogleAus()**<br>
This requests keyword generation for GoogleTrends Australia<br>
If automated then onLoad() is called.

**clickGoogleUSA()**<br>
This requests keyword generation from GoogleTrends USA<br>
If automated then onLoad() is called.

**clickRedditNewsHot()**<br>
This requests keyword generation from Reddit - Subreddit: News - Hot<br>
If automated then onLoad() is called.

**clickRedditNewsNew()**<br>
This requests keyword generation from Reddit - Subreddit: News - New<br>
If automated then onLoad() is called.

**clickRedditFunnyHot()**<br>
This requests keyword generation from Reddit - Subreddit: Funny - Hot<br>
If automated then onLoad() is called.

**clickRedditFunnyNew()**<br>
This requests keyword generation from Reddit - Subreddit: Funny - New<br>
If automated then onLoad() is called.

**clickEnterYourOwn()**<br>
The input field is enabled for user to enter keywords<br><br><br>
If automated then onLoad() is called.

**onclickStart()**<br>
Automation is started and the left controls are locked.

**onclickStop()**<br>
The browser is refreshed stopping all automation and any playing audio

**updateKWTBU()**<br>
When the input box text is changed then they keywords listed are updated.

**enableGoButton()**<br>
The disabled status of the Go button is set to false.

**disableGoButton()**<br>
The disabled status of the Go button is set to true.

**disableDiv(div)**<br>
INPUT: a DOM div<br>
OUTPUT: the CSS classes of the div are changed to stop user from being able to click inside the div

<**reenableDiv(div)**<br>
INPUT: a DOM div<br>
OUTPUT: the CSS classes of the div are changed to enable user to click inside the div

**onLoad()**<br>
INPUT: the system already has keywords set for generaton from previous user input.
OUTPUT: Block of text is returned from the server and sent for synthesis.<br>
vs<br>
INPUT: there is a queue of text waiting to be synthesised with a (keywords,text) pair in this queue<br>
OUTPUT: text sent straight for voice synthesis

This is activated by the Go button and is also called in automation. 

A queue is checked to see if any text has been generated waiting to be synthesised and played - if Yes then it is removed from the queue and sent straight to **synth()**.

If the queue is empty then a request is sent for text generation using keywords and the text generation model 'laurie'.

On text generation success a synthesis request is sent via **synth()** with the generated text. On text generation failure the user is alerted in the main text area.
___
## Other functions

**synth()**<br>
INPUT(text)

An XHR request is made to synthesise voice files from a block of text.

OUTPUT<br>
The server synthesises voice files and returns success.
On synthesis success then each line of synthesised voice is added to an array and this array sent to playSounds() to play each sound in sequence.<br>
If automated - then a Javascript worker is created (defined in worker.js) to automatically generate text and add it to the text queue

On synthesis failure - the server returns the line that synthesis failed on,the text block that was generated and these are displayed to the user

**randomIntFromInterval(min, max)**<br>
INPUT: integer min, integer max

OUTPUT: A random integer is generated from between the minimum and maximum

This is used in automation to select a keyword source.

**automatedGo()**<br>
This functoin is called in automation and starts off a cycle of text generation and voice synthesis.

INPUT: None

OUTPUT: Keyword source is randomly selected from:<br>
clickGoogleAus(), clickGoogleUSA(), clickRedditNewsHot(), clickRedditNewsNew(), clickRedditFunnyHot(),clickRedditFunnyNew()

The keyword generation functions call onLoad() if in automation