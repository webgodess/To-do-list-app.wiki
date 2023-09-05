# TECHNICAL AUDIT REPORT FOR : http://todolistme.net/


<img width="917" alt="Screenshot 2023-09-05 150452" src="https://github.com/webgodess/To-do-list-app/assets/36970748/5694b7b1-5fae-4a16-8071-263fee45d3c2">



* The first contentful paint (meaning the first moment text and images appear) 
is loaded at around 2.5 seconds and all the content is rendered at 
approximately 11 seconds. To be in the green zone, a page's FCP should occur in 1.8 seconds or less, so our website can do with soome improvement in regards to the FCP.Google fonts, Jquery and a css stylesheet are 
holding up the thread and are the main reasons it takes a long time for the 
first paint to be rendered.

* The largest contentful paint element was quite hight, it’s an image loaded at 
2.994s. This was the main hero image on the page.

* The total blocking time is 2.796 seconds, it’s the total amount of time where 
the main thread was blocked for long enough to prevent input 
responsiveness.

<img width="879" alt="Screenshot 2023-09-05 150659" src="https://github.com/webgodess/To-do-list-app/assets/36970748/c1e28595-6987-490d-a2e0-eb9d332ea86b">



<img width="911" alt="Screenshot 2023-09-05 151629" src="https://github.com/webgodess/To-do-list-app/assets/36970748/997082e1-9162-43cd-ade3-5e141efd4dbc">



* This page has 94 requests, the majority of them are ads and ad trackers. These 
requests are considerably slowing down the loading time and performance. 
We need to limit the amount of requests where possible. The delay from 
these requests could be solved by making them async or waiting until the 
page is fully loaded to call on ads and these other third-party platforms. They 
are not needed before. Another option is to preload or prefetch these 
resources, we can also do the same with google fonts.


![waterfall](https://github.com/webgodess/To-do-list-app/assets/36970748/b1ab7680-2b03-4c1f-a5d7-6dc9327635a0)

* JavaScript libraries such as lists.js and lib.js also block the thread, a solution to 
this would be if possible, skipping them altogether and creating the lists in 
vanilla JavaScript, if not we can try to regroup them in one folder then 
compress or minify the files.


* There are a number of insecure HTTP requests. Switching these to HTTPS is 
reccommended.

<img width="840" alt="Screenshot 2023-09-05 154746" src="https://github.com/webgodess/To-do-list-app/assets/36970748/2da1aff2-3495-4ec0-9d2e-c29fe8a4f51c">


Here are a few ideas to optimise the load time : 
* Preload the largest contentful page by using the following tag in the head of 
the HTML document : link rel="preload" as="image" 
href="http://todolistme.net/images/texture.png">.

<img width="694" alt="Screenshot 2023-09-05 154440" src="https://github.com/webgodess/To-do-list-app/assets/36970748/33609e80-5729-4bf4-a2db-88850f157296">



* Attention should be given to the numerous images that have long waiting 
times to be loaded and that greatly slow down the page interactivity time, the 
first step would be compressing them and converting them into next 
generation formats such as jpeg 2000 or WebP with better compression than 
PNG or JPEG. This will make the page load faster. We can also regroup them in 
a folder and call them when needed. 

<img width="252" alt="Screenshot 2023-09-05 153621" src="https://github.com/webgodess/To-do-list-app/assets/36970748/baae54ee-27da-4d45-88c5-18893af6f495">


<img width="417" alt="Screenshot 2023-09-05 153855" src="https://github.com/webgodess/To-do-list-app/assets/36970748/11feb1ce-1107-4451-9b66-5330e75ec628">


* 27 files were hosted without using a CDN , a CDN should be implemented in 
order to get better performance, increased reliability and resilience against 
cyber attacks.
* Add a Meta Viewport Tag to make the site more mobile friendly.
* The final DOM HTML size is larger than the initial HTML delivered, this could 
be due to over-reliance on JavaScript for generating content. A solution 
would be to look for ways to deliver more HTML content from the start.
* Vanilla JavaScript should be priviledged over jquery as there is a blocking time 
of 585 ms with scripts coming from jquery.
* The cumulative layout Shift is (0.104), these shifts may be caused by images 
missing aspect ratio. Aspect ratios should be added to images.
Our App is still rather small but we are on the right track, we have a fast first 
contentful paint time at only 0.4 seconds and the largest contentful paint was at 0.5 
seconds. We have a very minute amount of images, unlike the competitor and we 
have modularised code thanks to the usage of the MVC pattern. If we plan on using 
more images in our app we should use formats such as WebP that allow for better 
optimisation and compression.


When we scale up our app, we should use CDN’s to distribute static assets such as 
images and javascript in order to reduce loading times. The competitot’s site didn’t 
perform too well on the accessibility front, we have to implement better accessibility 
of our app and also make the app mobile friendly. If we plan on having ads and third 
party ad trackers we should consider async and deferred loading which would allow 
our page to continue rendering while these resources load in the background, 
reducing blocking