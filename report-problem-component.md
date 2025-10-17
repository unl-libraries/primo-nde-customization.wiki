Description of the Report a problem custom Component for Primo NDE

We wanted this button to only show up on full record displays, and pass along information on the search query along with the record information to an external form in another product.

> _Note that the imports are not the only ones needed for the entire component, just explanatory for the particular item_

To facilitate that, we needed to pull up the current record URL via the imported `Location` from `@angular/common` with this.location.path().
```
import { Location } from '@angular/common';

export class ReportProblemComponent implements OnInit {
    constructor(private location: Location) { }
    ngOnInit(){
          this.currentURL = this.location.path().split('?'); //provides the URL in one field and the query parameters in another - we can do more if needed.
        [....]
    }
}
```

To make sure we got the correct record information regardless of whether we visited a fresh result, or were paging through a set, we needed to have some Observable variables to hold the record information we retrieved from the store and subscribe to it: 

```
import { inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { Observable, Subscription } from 'rxjs';

export class ReportProblemComponent implements OnInit{
        @Input() private hostComponent!: any; //needed for retrieving data from the record as well
        public store = inject(Store);
        record$: Observable<any> | undefined;
        ngOnInit(){
              this.record$ = this.store.select(selectFullDisplayRecord);
              this.record$.subscribe((record) => {
                this.recordID = record?.pnx?.control.recordid[0];
              }
         }
}
```