This is a fork of ExLibris' custom module code for creating integrations for the new Primo NDE interface, customized for use at the University of Nebraska Lincoln.

This code was developed for use with [Angular 18](https://v18.angular.dev/overview).  

The custom components are as follows:

1. **AskUsChat** - simple javascript code from SpringShare.  Resides in `src/assets/js/custom.js`.  Corresponding styles are stored in the `src/assets/css/custom.css` folder.  All that is needed is for these files to be in the assets of the zipped up folder uploaded to the desired view.

The next two items are custom components:

2. **Report a problem** - consists of the 4 files in the `src/app/report-problem/` folder:
  * `report-problem.component.html` - contains the HTML used in the display.  May need adjusting to make use of the newer classes available in Primo NDE.  Currently some items hardcoded.
  * `report-problem.component.scss` - sass stylesheet for the problem reporting HTML.  Can use variables here if needed. 
  * `report-problem.component.spec.ts` - for setting up tests 
  * `report-problem.component.ts` - where the bulk of the angular code resides.  
To include this item, modify the `customComponentMappings.ts` file in the custom module folder under `src/app`:
```
import { ReportProblemComponent } from '../report-problem/report-problem.component';
// Define the map
export const selectorComponentMap = new Map<string, any>([
	['nde-record-availability-after', ReportProblemComponent],
]);
```
For more information see the specific page for this component: [Custom Report Problem component](report-problem-component)

3. **Hathi Trust Availability** - consists of:

Two files that make up the 'Hathi Trust' service under `src/app`: 
 * `hathi-trust.service.spec.ts` 
 * `hathi-trust.service.ts` - Defines and makes the calls to lookup items in Hathi Trust

and the 4 custom component files under `src/app/hathi-trust-availability/`
 * `hathi-trust-availablity.component.html`- the HTML to be shown
 * `hathi-trust-availablity.component.scss` - the sass stylesheet
 * `hathi-trust-availability.component.spec.ts` - for test setups
 * `hathi-trust-availability.component.ts` - the angular code for finding the ids in the Primo records to search against

To include this component, modify the custom module's `customComponentMappings.ts` file under `src/app/`:
```
import { HathiTrustAvailabilityComponent } from '../hathi-trust-availability/hathi-trust-availability.component'; 
// Define the map
export const selectorComponentMap = new Map<string, any>([
	['nde-record-availability-bottom', HathiTrustAvailabilityComponent]	

]);
```
For more information see this page [Custom Hathi Trust Availability component](hathi-trust-component)

If you use both components, the `customComponentMapptings.ts` file should look like this:
```import { ReportProblemComponent } from '../report-problem/report-problem.component';
import { HathiTrustAvailabilityComponent } from '../hathi-trust-availability/hathi-trust-availability.component'; 
// Define the map
export const selectorComponentMap = new Map<string, any>([

	['nde-record-availability-after', ReportProblemComponent],
	['nde-record-availability-bottom', HathiTrustAvailabilityComponent]	


]);
```
