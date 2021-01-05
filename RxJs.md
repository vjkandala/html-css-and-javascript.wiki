RxJs : Reactive extension for javascript

* Observables
  * * var obser = new Observables((x) = > {
       
                  x.next("Scene 1");
                
                  x.next("Scenen 2"); ) }

   * * Wrap inside Button click method as below 
 
           click() { new obser.subscribe({next(x) => console.log(x)})

* Subscribe
* unsubscribe
* stream of data
* Operators
* Subject