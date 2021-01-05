JavaScript Basics

* Javascript is single threaded and has single stack 
* consider running for(int i=0;i<1000000;i++) console.log('priting'); --- this
  line blocks the browser and we wont be able to click or perform any action
  to handle this we have 
  1. callback
  2. promise
  3. observables(combination of callback and promise)
* There are seven types of datatypes 
  1. number - primitive datatypes
  2. string - primitive datatypes
  3. boolean- primitive datatypes
  4. null - set by the user, it is object type 
  5. undefined - if we dont set the value,javascript engine will assign as undefined.   
  6. object - key-value pair var a = {name:"vijay",test:"abc"}
  7. symbol - will be discussed later
* All others are objects other than primitives and undefined
* Execution context - Two Types : 
  1. Global Execution context 
  2. Execution context created when function is called
* Two phases in the Execution context 
  1. Creation Phase - memory gets allocated 
     * * console.log(a) // displays as undefined - this is called hoisting
     * * var a = 10;
     * * console.log(a) // 10
  2. Execution Phase - Js engine executes line by line 
* Scopes : 
     * * Global 
     * * Local
     * *  No block scope for var ex : 
          > > > var b = 10;

          > > > var func1 = function(){

          > > > for(var i =0;i<10;i++){

          > > > var b = 20;

          > > > console.log(b); // 20

          > > > }

          > > > console.log(b); // 20

          > > > }

          > > > func1();

     * * Above programs displays as 20,20 since var has no block scope, replace with let which has block scope 
* Callbacks 
  * * Functions are first value objects
  * * * Function can be stored as variables
  * * * function can be send as parameter to a function - this is callback
  * * * function can be returned from a function
        > var func = function(func_var){ func_var();} ;

        > func(func1); -- func1() is function which is called, this is called as callback

        > var func1(){console.log(''hello);}
   * * * callback hell(Drawbacks)
   * * * * Maintainability
   * * * * Erros are hard to handle
   * * * * Mixing input and output
* Promise
  * * You are promising that you will send value after certain period of time to js engine
  * *  Syntax - 
       > var promObj = new promise((resolve,reject) => {//Async call}); 

       > promObj.then(() => {console.log('Success'),() => {console.log('Failure')}});
  * * Promosing States 
      * * * Pending
      * * * Fullfied
      * * * Rejected
  * * Advantages 
      * * * Maintainable
      * * * Easy to handle errors 
      * * * East to segregate success and failures 
  * * Disadvantages
      * * * cannot be reused - Once used it is dead
      * * * cant unsubscribe the promise
* Closure 
  * * Access to the context in which it created even though it is returned
      > var func = function(){
       
        var a = 10;
 
       var innerFunc = function(){
  
       return {b:a+10}
     
       };
      
       return innerFunc;
   
       };

       var innerFunc = func(); //Here we returned
  
       console.log("InnerFunction",innerFunc()); // we can get the values even though it is returned
 
       var ret = innerFunc();

       console.log("ret",ret.b);
* Async - whatever you put inside this async block converted to promise 
        
        let func2 = async() => { return 1; }

        func2().then((data) => {console.log(data)});


