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
