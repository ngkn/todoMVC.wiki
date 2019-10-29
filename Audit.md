# Audit

In order to scale our application which means making the application serve more users, a performance analysis was made on: http://todolistme.net/ to identify potential areas of improvement and new features.

## Get started
All the tests were done with the Chrome DevTools in Incognito Mode to avoid noise in the performance measurements.
Storage was also deleted before loading the page which is essentially how first time visitors experience the site.

Performance metrics does Lighthouse (tool developed by Google for improving the quality of web pages) measure:
* **First Contentful Paint**: first time the browser paints any content from the DOM (text, image, canvas, etc) on the screen. 
* **First Meaningful Paint**: the first part of the content rendered readable or viewable to the visitor. Depending on the content we want to determine what the visitor should see first.
* **Speed index**: measures how quickly all above-the-fold content is painted on screen. The earlier the pixels are painted, the better you score on metric.
* **First CPU Idle**: defined as the first point at which the page could respond quickly to input.
* **Time to Interactive**: defined as the first point at which everything is loaded such that the page will quickly respond to any user input throughout the page.
* **Max Potential First Input Delay**: measures how fast the app is in responding to user input. Estimated input latency should be under 50 ms.

Performance score color-coded:
* 0 to 49 (slow): **Red**
* 50 to 89 (average): **Orange**
* 90 to 100 (fast): **Green**

:warning: The performance score is determined from the performance metrics only. The Opportunities/Diagnostics sections do not directly contribute to the performance score.

## Analyzing performance
After launching the analysis, we get this

### Desktop

<img src="https://github.com/ngkn/todo-list/blob/master/docs/images/Performance%20Desktop%20Competitor.PNG" alt="Performance Desktop Competitor" width= "700">

The Lighthouse show us that the Performance is average and can be improved to be fast. Let's see the causes that slow down the site below

#### Diagnostics - What's happening when the page is loading
* Ensure text remains visible during webfont load

A large amount of font data using @font-face are loading when the page renders. This can cause delay (up to several seconds) where the content is blank while waiting for the fonts to load.

* Serve static assets with an efficient cache policy - 29 resources found

The web server doesn’t have the correct HTTP cache headers implemented. Or the headers might exist, but the cache time is set too short.

* Critical Requests Depth - 13 chains found

The length of chains and some resources (CSS, JS, images) slow down page loading.

* Third-Party Usage 

<img src="https://github.com/ngkn/todo-list/blob/master/docs/images/Third%20Party.PNG" alt="Third Party" width= "700">

Third-party scripts present on the screen below may be a performance concern.
Indeed, Third-party scripts are a predominant cause of performance slowdowns and are often caused by resources outside of control. These issues can include Firing too many network requests to multiple servers or Sending large, unoptimized image files or videos for example.

* Render-blocking resources

<img src="https://github.com/ngkn/todo-list/blob/master/docs/images/Sources.PNG" alt="issue: sources" width= "700">

Solid green means that line of code executed while Solid red means it did not execute.

Some resources are blocking the first paint of the page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.

* Serve images in next-gen formats

Image formats like PNG or JPEG can consume more data.

#### What the site is doing well

* Excessive DOM size is avoid - 357 elements

Browser engineers recommend pages contain fewer than ~1,500 DOM elements.

### Mobile devices

In mobile, after launching the analysis we get this:

<img src="https://github.com/ngkn/todo-list/blob/master/docs/images/Performance%20Mobile.PNG" alt="Performance on mobile" width= "700">

#### Diagnostics - Based on Nexus 5X - Mobile CPU simulated (4x slowdown)

The Lighthouse show us that the Performance is very slow. Indeed, the site is not responsive. The diagnostics list the same issues that on Desktop but with a bigger impact on the performance. The main issue is:

* Serve images in next-gen formats

<img src="https://github.com/ngkn/todo-list/blob/master/docs/images/Texture.PNG" alt="issue: texture.png" width= "700">

## Comparison

The competitor site stand apart with these additional features:

* Categories and lists can be added to classify the tasks.

* Tasks can be classified in different ways (Randomly, top 3...).

* To-do list can be printed.

* Tasks can be drag into another list or simply up to the done section.

* Postpone a task to be performed by selecting a date can be done.

* Open lists in a remote window can be done.

* Interact with social media can be done.

* Action performed can be undone.

* Users can sign up and log in.

The competitor offers a lot of extra features to improve users experience. Indeed, even if the performance is average, the presence of these additional features is a significant advantage compared to our application which stand apart by a high performance with little features.

Our app performance (based on a local server) 

<img src="https://github.com/ngkn/todo-list/blob/master/docs/images/Performance%20Desktop%20Todos.PNG" alt="Performance app to-do list on Desktop" width= "700">

## Optimize website speed

#### Opportunities - Specific tips to improve the page's performance

* The font-display value actually needs to be set inside the @font-face block of CSS indeed. It can control how web fonts are swapped with system fonts while/after they load.

More informations: https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display

* Specify a long expiration date for static resources (up to 1 year) can speed up repeat visits to the page.

* Resources needs to be minimize : images, CSS and JS files.

* Limit the number of redundant third-party providers. Load third-party code after the page has primarily finished loading.

*  Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.

* Integrate critical JS / CSS files online and defer all non-critical styles / JS.

* Privilege image formats like JPEG 2000, JPEG XR, and WebP that often provide better compression, which means faster downloads and less data consumption.

* Improving server response times
