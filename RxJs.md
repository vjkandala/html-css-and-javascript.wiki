RxJs : Reactive extension for javascript

* Observables
  * * var obser = new Observables((x) = > {
       
                  x.next("Scene 1");
                
                  x.next("Scenen 2");

                  x.complete("movei completed") ) }

   * * Wrap inside Button click method as below 
 
           click() { new obser.subscribe({next(x) => console.log(x),

                     error() => console.log('error'),

                     complete()=>console.log('completed')})

* Subscribe
* unsubscribe
* stream of data
* Operators
* Subject