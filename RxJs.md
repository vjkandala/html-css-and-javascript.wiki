RxJs : Reactive extension for javascript(https://www.youtube.com/watch?v=1x76Thm5ApU&ab_channel=TechBoxToUnbox)

* Observables
  * * var obser = new Observables((x) = > {
       
                  x.next("Scene 1");
                
                  x.next("Scenen 2");

                  x.complete("movei completed") ) }

   * * Wrap inside Button click method as below 
 
           click() { 

                    var sub = new obser.subscribe({next(x) => console.log(x),

                     error() => console.log('error'),

                     complete()=>console.log('completed')})

                     sub.unsubscribe();

* Subscribe
* unsubscribe
* stream of data - (from and of) other way to create observables
                    
                    Heroes = ["A","B","C","D"];

                    from(this.heroes).subscribe((p)=>console.log(p)); // Display each element

                    of(this.heroes).subscribe((p)=> console.log(p)); // Display in array
 
* Operators - pipe - map
  * *  var sub = new obser.map((x)=>x.toString().toUpperCase()).subscribe({next(x) => console.log(x),

* Interval - used to call a service for every x period

              var myInterval = interval(2000); //2 sec

              btnClick(){ this.myInterval.subscribe(()=> console.log(Displaying))} // Display every 2 second
 
* Subject - Its holds the subscribers data as stack/array internally and emits the data by calling next()
https://www.youtube.com/watch?v=CBTOndr6D30&list=PL5gNKLQOAmiH7d5jUr1_lpBL6e3wjPrHL&index=50&ab_channel=TechBoxToUnbox

             var sub = new Subject();

             btnClick(){this.sub.subscribe((x) => console.log(x));}

             this.sub.next(); // only then it emits the data but in subscribe emits data at time of subscription
     * * Behaviour Subject - Same like observable - Subject - cant set Initial value but Behaviour we can set Initial value

              var sub = new BehaviourSubject(1) - //1 is initial value, whoever subscirbe will recieve

     * * Reply Subject - Holds the buffer size which holds the previous subscribers stream of data from previous 

              var sub = new ReplaySubject(3)

     * * Async Subject - Results will be displayed after complete 

              var sub = new AsynchSubject(3)  