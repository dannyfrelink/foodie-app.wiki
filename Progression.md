## Week 1:

The first week was mostly about getting to know your classmates. Therefore, there were a couple introduction exercises to start with. The week then continued with creating a business card for yourself using code. I struggled a long time with the design I wanted to use for my business card, but eventually I am happy with the result. I decided I wanted to add some animation to my business card as well, so I created a small badminton swing animation for it and a little graph animation on the back (the card can rotate). For the animation I used Greensock (Gsap). I also put together a simple team page with my teammates where you can click on the pictures to show our business cards (no live version).

* [Link to my business card repo](https://github.com/dannyfrelink/business-card)
* [Link to our team page repo](https://github.com/Rascalov/web-app-from-scratch-2122-DZT)

## Week 2:

In our second week, we got to start working on our final assignment. I had to choose a user story that interested me the most and I decided to work on the [Healthy food checker](https://github.com/cmda-minor-web/web-app-from-scratch-2122/blob/main/course/healthy-food-checker.md) user story. The reason I chose this user story, is because I think there is a lot of room to learn new things. I have to implement a barcode scanner, which is something I have no idea how to do. After some work during the two days this week, I got a nice start to the project. I created a barcode scanner which worked and started the styling of my pages. 

### Barcode scanner
```js
async function startDetecting() {
    const barcodeDetector = new BarcodeDetector();
    let itemsFound = [];
    const mediaStream = await navigator.mediaDevices.getUserMedia({
        video: { facingMode: 'environment' },
    });

    let barcodeValue;

    const video = document.createElement('video');
    video.srcObject = mediaStream;
    video.autoplay = true;

    videoDiv.append(video)

    const render = () => {
        barcodeDetector
            .detect(video)
            .then((barcodes) => {
                barcodes.forEach((barcode) => {
                    if (!itemsFound.includes(barcode.rawValue)) {
                        itemsFound.push(barcode.rawValue);
                        barcodeValue = barcode.rawValue;
                        fetchWithBarcode(barcodeValue);
                    }
                });
            })
            .catch(console.error);
    }

    const renderLoop = () => {
        requestAnimationFrame(renderLoop);
        render();
    }
    renderLoop();
}
```

Landing page             |  Scanner page
:-------------------------:|:-------------------------:
![Progression picture 1 week 2](https://github.com/dannyfrelink/foodie-app/blob/main/images/progression-wiki1.png)  |  ![Progression picture 2 week 2](https://github.com/dannyfrelink/foodie-app/blob/main/images/progression-wiki2.png)

## Week 3:

This week started off with refactoring my previous written code. I already tried to separate most of my code in modules, but this time I wanted to do this for real. I searched for all access code that could be in a separate file. As a result, I ended up with a lot of files with each their own purpose. 

After refactoring, I continued to work on my application. I added a loading state by creating an observer in JS. When the observer observes that my element comes into screen, the loading state will end. I then went on to the next state of my application, the error state. I wanted to give a pop-up when there was a barcode scanned that couldn't be read. In this pop-up, I wanted to give the user the opportunity to fill in the barcode and search for it that way.

Loading state             |  Error state
:-------------------------:|:-------------------------:
![Progression picture 1 week 3](https://github.com/dannyfrelink/foodie-app/blob/main/images/progression-wiki3.png)  |  ![Progression picture 2 week 3](https://github.com/dannyfrelink/foodie-app/blob/main/images/progression-wiki4.png)

With my states now working, I could continue to work on my product page (the page that shows the info of the products). I first searched through the data inside the API to look for the parts I wanted to use. Of course the product name and an image were part of this. I also found  a list of all ingredients that I wanted to include. As well as that, there was a list of all allergens and the quantity of the product that I included. At last, I added a button that allows the user to scan the next product.

Product page (top)             |  Product page (after scroll)
:-------------------------:|:-------------------------:
![Progression picture 3 week 3](https://github.com/dannyfrelink/foodie-app/blob/main/images/progression-wiki5.png)  |  ![Progression picture 4 week 3](https://github.com/dannyfrelink/foodie-app/blob/main/images/progression-wiki6.png)

Week 4:

This week is all about the finishing touches on my project. I worked on some bugs that were still in my code. I also added hash routing to my website, so the user can search on the barcode they would like. Sadly, I didn't have enough time to clear all bugs from my project, since I didn't have time or couldn't find a solution.

I also worked on the control flow of my project. I made one end of last week and got some feedback on that one. This week, I processed this feedback and created a new control flow of my website.

### Last week:
![Control flow v1](https://github.com/dannyfrelink/foodie-app/blob/main/images/control-flow.jpg)

### This week: 
![Control flow v2](https://github.com/dannyfrelink/foodie-app/blob/main/images/control-flow-v2.jpg)

Control flow:
///////////////////////////    IMAGE    ///////////////////////////