## Required Tools

1. Chromium Browser
2. Node.js & npm
3. Puppeteer

### Chromium Browser

If the machine don't have Chromium Browser, Please install to avoid any consequences later.
Please run following command to install Chromium Browser:

`sudo apt install chromium-browser`

### Node.js & npm

If the machine don't have Node.js & npm, Please install to proceed to next step.
To check if the machine have Node.js installed, run this command in terminal:

`node -v`
To check if the machine have Node.js installed, run this command in terminal:

`npm -v`

Please run following command to install Node.js & npm _(recommended by [Scrape Hero](https://www.scrapehero.com/how-to-take-screenshots-of-a-web-page-using-puppeteer/))_:

`sudo apt install curl`

`url -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -`

`sudo apt install nodejs`

Please refer to [Node Source](https://github.com/nodesource/distributions) for other versions.

### Puppeteer

Before Install Puppeteer, we need to make sure npm has initialized or not in the project directory, so please create/ go to the project directory where you want to install Puppeteer and run following command:

`npm init`

Hit enter for each question asked. This will create a file called package.json inside the directory if you don't have.

Next, we’ll have to run the command to install puppeteer:

`npm install puppeteer --save`
