## How to create your own API - walkthrough

### Steps
#### SCRAPING
* Running a Node script
* Serving a webpage
* Fetching a webpage
* Parsing content

#### SAVING
* Introducing JSON
* Writing to a file
* Appending to a file

#### SERVING
* Catching an endpoint
* Parsing a request
* Sending back the appropriate data

***

### SCRAPING

#### Running a Node script

* Node is just a way to write JavaScript in your terminal, and write server-side code. Server-side code allows you to do things such as choosing what content to display to the user (with things like user profiles, databases, newsletter subscriptions, etc.)
* First things first, then, we need to install NodeJS, by downloading it [here](https://nodejs.org/en/). Once that's done, you should be able to open up your Terminal (OSX/Unix) or your console (Windows), and type `which node`, and have something along the lines of `/usr/bin/node` show up. If that's not the case, then something went wrong with your installation :/

* You can now write Javascript and run that code directly in your console by typing `node *name_of_your_script.js*`

#### Serving a webpage

* Node is mostly used to create web applications, which means that, at some point, we are going to need to write some code to serve some content. It's possible to write this in *pure* Node code, but that would be very tedious, and smarter people than us have made it easier for the rest of the world to do so, by distributing *packages*. * Packages are pieces of code that are put up online and that anybody can re-use. In our case, we are going to use a package called *express*, which allows us to build web servers.
* To install *[express](https://www.npmjs.com/package/express)*, we need to be in the same directory as our server code, and we type `npm install express` in our console. We should see a bunch of output, concluded by `Successfully installed Express`.
* Now that we have downloaded the *Express* code, we need to include it in our code. You can see a very basic web server code with *express* [here](https://github.com/pierredepaz/diy-api/blob/master/01_scraping/b_basic_server.js).
* If you run that code by typing `node b_basic_server.js`, and then go to `localhost:2046` in your browser to see what we're serving!

#### Fetching a webpage

* If we're going to serve content, we first need to find, save and organize that content. Doing that automatically on the web is called **scraping**.
* Node has a package for **requesting** called *[request](https://www.npmjs.com/package/request)*. To install it, we do the same thing we did for *express*, type `npm install request`.
* We can then ask our script to request a web page, in order to then go through it and extract the elements we want. You can find that code [here](https://github.com/pierredepaz/diy-api/blob/master/01_scraping/c_basic_fetcher.js).

#### Parsing a webpage

* Now that we can request a webpage, we need to *parse* it; that is, we need to load the HTML, make sense of it, and only extract the content that we want. To do that, we start by installing [cheerio](https://www.npmjs.org/package/cheerio) by typing `npm install cheerio`
* **Inside the callback function for our request**, we load the *body* that we get back into cheerio. We can then ask to get the content inside any HTML element, by tag name, by class, or by id.
* For example, we can inspect a webpage by opening the web console (`Window > Developer > Developer Tools` on Chrome), look for the particular class of the item that we're interested in and specify that to `cheerio`. If our page includes something like that `<span class="name">Erik Prince</span>`, in order to extract that data, we would need to write:
```
var $ = cheerio.load(body);
var name = $('.name').text();
```
* To see what that looks like for the [NYU Board of Trustees page](https://www.nyu.edu/about/leadership-university-administration/board-of-trustees.html), look at [this example](https://github.com/pierredepaz/diy-api/blob/master/01_scraping/d_basic_parser.js)
***
### SAVING

#### Introducing JSON

* JSON stands for JavaScript Object Notation, and is a very convenient way to save data. A typical object would look like this:
```
var person = {
    'first_name': 'Pierre',
    'last_name': 'Depaz',
    'nationalities' : ['FRA', USA']
};

console.log(person.first_name); //outputs 'Pierre'
console.log(person.nationalities); //outputs '['FRA', 'USA']'
console.log(person.nationalities[1]); //outputs 'USA'
```

#### Writing to a file

* If we want to make our data more permanent, we need to write that data to an external file -in our case a file ending in `.json`.
* In order to do that, we must first include a package that allows us to access the filesystem. That package is called `fs`, and we don't need to install it through npm, it already comes with Node.
* `fs` has a function called `writeFile(*path*, *data*, *callback*)` which writes (1) to a file (that's the path you need to provide, something like `data/results.json`), (2) some data (that's the data we want to save, and it needs to be of type `string`, not JSON, or HTML, or numbers, or images.
```
var fs = require('fs');
var myData = 'lorem ipsum and so on';
fs.writeFile('snippet.txt', myData, function(){
    console.log('successfully written to file!');
});
```
* If you run the above code, **and assuming you already have a file called *snippet.txt***, then you should find the sentence `lorem ipsum and so on` written inside `snippet.txt`, inside the same folder as your script. You can take a look at [this script](https://github.com/pierredepaz/diy-api/blob/master/02_saving/c_writing_to_file.js) for a working example.


#### Appending to a file

* The problem is that `fs.writeFile()` always re-writes the whole file. In order to avoid that we need to (1) read the existing file, (2) add our content to that file, and (3) write the updated content to the same file.
* To look at a working example, take a look at [this script](https://github.com/pierredepaz/diy-api/blob/master/02_saving/d_appending_to_file.js).

***

### SERVING

#### Serving an endpoint

#### Parsing a request

#### Sending back the appropriate data