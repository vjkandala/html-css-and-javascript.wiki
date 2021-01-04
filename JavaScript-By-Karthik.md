JavaScript Basics

* Javascript is single threaded and has single stack 
* consider running for(int i=0;i<1000000;i++) console.log('priting'); --- this
  line blocks the browser and we wont be able to click or perform any action
  to handle this we have 
  1. callback
  2. promise
  3. observables