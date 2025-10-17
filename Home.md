Welcome to the primo-nde-customization wiki!

This is a fork of ExLibris' custom module code for creating integrations for the new Primo NDE interface.

This code was developed for use with [Angular 18](https://v18.angular.dev/overview).  

The custom components are as follows:

1. **AskUsChat** - simple javascript code from SpringShare.  Resides in `src/assets/js/custom.js`.  Corresponding styles are stored in the `src/assets/css/custom.css` folder

The next two items are custom components:

2. **Report a problem** - consists of the 4 files in the `src/app/report-problem/` folder:
  * `report-problem.component.html` - contains the HTML used in the display.  May need adjusting to make use of the newer classes available in Primo NDE.  Currently some items hardcoded.
  * `report-problem.component.scss` - sass stylesheet for the problem reporting HTML.  Can use variables here if needed. 
  * `report-problem.component.spec.ts` - for setting up tests 
  * `report-problem.component.ts` - where the bulk of the angular code resides.  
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
For more information see this page [Custom Hathi Trust Availability component](hathi-trust-component)

