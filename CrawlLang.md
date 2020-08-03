# 1 Introduction
CrawlLang is a scripting language for web scraping (crawling). It allows its users to succinctly define web scraping actions and gather data from websites with the Creepy Crawly tool.

The idea is that if the user wants to gather data from websites, they shouldn’t be bothered with minute details of how their scraping engine or framework of choice works. Verbosity can allow greater flexibility when it comes to web scraping, but most of the times it can provide a lot of overhead work.
 Most websites follow the same simple principles of displaying data. This is mostly because of agreed-upon ergonomic design principles for web user interfaces. Most use cases can be predicted beforehand. To set a few examples: tabular data is usually displayed in a \<table> HTML tag; search refining is usually done by clicking on possible tag elements or by filtering via a dropdown list (\<select> tag); images have their sources as links to files or as base64 strings; buttons are usually clicked to start an action; textual input fields are there to receive data as strings etc.

 Practically, one could write a configuration file detailing what should be done on a website to scrape interesting data. This configuration file could be sent to a program that interprets it and executes the detailed steps. This program could be a bunch of if-statements awaiting agreed-upon configurations to appear in the configuration file text. This was the original idea behind Creepy Crawly – it was supposed to use a simple configuration file for setting the scrape run.

Of course, these predictions are accurate up to a point, so there is a need for some leeway if execution tweaks are required. The best way to enable tweaking is to convert a configuration into a script. In other words – the configuration file now evolved into an execution script. Scripting the scraping execution allows not only the ability to make simple tweaks, but also enables Creepy Crawly to be more extensible and upgradeable in its functionalities.

A script needs to be defined by a set of rules – a language. In the case of Creepy Crawly – the language to define scripts is CrawlLang. CrawlLang started off as a few expected settings in a configuration file, but in the end sprang out as a scripting language. CrawlLang was developed in parallel with Creepy Crawly. An unlucky website would be taken as a testing target. CrawlLang and Creepy Crawly features would be developed in order to scrape the target website.

The first website showed a requirement for commands to extract text and images, but also to repeat those actions iteratively for each click on an element – this led to the development of EXTRACT_IMAGE, EXTRACT_TEXT and FOREACH_CLICK commands. A second website showed a requirement for traversing paging – this led to the development of DO_WHILE_CLICK and WHILE_CLICK commands. Another website showed there are pitfalls of the FOREACH_CLICK command, so a FOREACH_HREF command was developed.

In that way CrawlLang was being developed – unlucky website by unlucky website. As it will be shown in the continuation of this document, CrawlLang can already be used to scrape a lot of websites. This doesn’t mean that CrawlLang won’t be developed further to fix bugs and add functionalities – on the contrary: there are long ways to go yet.

# 2 Command reference
CrawlLang doesn’t support variables yet – but it might in the future.

CrawlLang is case sensitive!

Commands in CrawlLang are separated into two groups: simple and complex commands. Simple commands define simple actions to be done on a web page – from awaiting an element to appear to extracting some text. Complex commands contain a block of simple commands that are executed in a certain way.
 
The only thing to be on a watch for in CrawlLang is execution contexts. Actively interacting with page elements may lead to a redirect to another web page, so the rest of the script after the redirect is ran in a different web page setting. To avoid such messes in loops (and other complex commands) and enable idempotency of loop iterations, each iteration of a loop is run in a new context that starts off as a duplicate of the current context. This is also true for starting loops – a loop duplicates the current context and begins iterating over the command block.

In the following chapters each complex command will be specified together with its context control behavior. Also, it will be pointed out if a command can change the current web page context.

## 2.1 Comments
CrawlLang supports multiline comments. A comment is added as follows:
```
/* this is a comment */
/* this is
   also a comment */
/* WAIT_MS 5000 */
```

## 2.2 ON ROOT command
The ON ROOT command is classified as a simple command, but because of its special meaning in a script it will be reviewed separately from other simple commands. It is also the only simple command to have a command block. 

The ON ROOT command marks the beginning of a script. It is used to annotate at which URL the script starts executing.  With its execution the first execution context at the given URL  is prepared.
```
ON ROOT ‘<starting_url>’ DO {
	/* the script */
}
```
It is recommended that the starting URL is specified with a protocol prefix (http:// or https://), although Creepy Crawly running on Selenium defaults this to HTTP. The following is an example of ON ROOT that starts a script at Google’s homepage:
```
ON ROOT ‘https://www.google.com’ DO {
	/* the script */
}	
```
## 2.3	SIMPLE COMMANDS
### 2.3.1	CLICK
The CLICK command executes a click action on an element with the given CSS selector. This command simulates an actual mouse click, so beware it may cause the current context to redirect to a new page. The CLICK command is irreversible, so the context cannot be trivially  returned to its original state. To click on an element with context recovery see 2.4.6.

A CLICK command is used as follows:
```
CLICK ‘<css_selector>’;

CLICK ‘a#my-button’;
```
### 2.3.2	WAIT_MS
The WAIT_MS command pauses all command execution for an amount of time given in milliseconds. The WAIT_MS command is used as follows:
```
WAIT_MS <time_in_milliseconds>;

WAIT_MS 5000; /* wait for 5 seconds */
```
### 2.3.3	WAIT_FOR
The WAIT_FOR command waits for an element with a given CSS selector to appear for a given amount of time in milliseconds. WAIT_FOR pauses the script and continues execution if an element is loaded or if the allotted time has expired. The WAIT_FOR command is used as follows:
```
WAIT_FOR ‘<css_selector>’ <time_in_milliseconds>;

WAIT_FOR ‘div.content-pane’ 3200;
```
### 2.3.4	EXTRACT_TITLE
The EXTRACT_TITLE command is used to extract the current page’s title. The extracted title corresponds to the one defined in the title meta-tag. EXTRACT_TITLE is used as follows:
```
EXTRACT_TITLE;
```
### 2.3.5	EXTRACT_TEXT
The EXTRACT_TEXT command is used to extract text from an element with the given CSS selector. The EXTRACT_TEXT command is used as follows:
```
EXTRACT_TEXT ‘<css_selector>’;

EXTRACT_TEXT ‘p#funny-joke’;
```
EXTRACT_TEXT also has a command extension. Adding a WITH REGEX extension allows one to filter the extracted text by a regular expression. The complete command is used as follows:
```
EXTRACT_TEXT ‘<css_selector>’ WITH REGEX r‘<regex>’;

EXTRACT_TEXT ‘p#availability’ WITH REGEX r‘\d+’; 
```
### 2.3.6	EXTRACT_SCRIPT (NOT IMPLEMENTED)

###2.3.7	EXTRACT_TO_CSV
The EXTRACT_TO_CSV command is used to extract text from multiple elements with given CSS selectors and represent the text as a CSV n-tuple. The command accepts multiple CSS selectors separated by a comma. The command must specify at least one element CSS selector – in this case it is the equivalent of the EXTRACT_TEXT command.  The EXTRACT_TO_CSV command is used as follows:
```
EXTRACT_TO_CSV ‘<selector1>’, ‘<selector2>’, ‘<selector3>’,…;

EXTRACT_TO_CSV ‘p.name’, ‘p.price’, ‘p.amount’, ‘p.availability’;
```
### 2.3.8	EXTRACT_IMAGE
The EXTRACT_IMAGE command is used to extract an image with the given CSS selector. It does not matter whether the image’s src attribute is a URL or a base64 string. The command is used as follows:
```
EXTRACT_IMAGE ‘<css_selector>’;

EXTRACT_IMAGE ‘img.naughty-pic’;
```
### 2.3.9	EXTRACT_ALL_IMAGES
The EXTRACT_ALL_IMAGES command is used to extract all images on a page with the given CSS selector. The command is used as follows:
```
EXTRACT_ALL_IMAGES ‘<css_selector>’;

EXTRACT_ALL_IMAGES ‘img’; /* this extracts all images from a page */
```
### 2.3.10	EXTRACT_HREF
The EXTRACT_HREF command is used to extract the value of the href attribute of an element with given CSS selector. The command is used as follows:
```
EXTRACT_HREF ‘<css_selector>’;

EXTRACT_HREF ‘a.interesting-link’;
```
### 2.3.11	INPUT
The INPUT command is used to input a text value into a text-editable element with a given CSS selector. The command is used as follows:
```
INPUT ‘<css_selector>’ (‘<some_value>’);

INPUT ‘input[type=”text”].username’ (‘myUsername’);
```
### 2.3.12	SUBMIT
The SUBMIT command is used to submit a form or initiate a form submission on a form sub-element. The command is used as follows:
```
SUBMIT ‘<css_selector>’;

SUBMIT ‘input[type=”submit”]’;
```
