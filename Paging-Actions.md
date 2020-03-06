## GoPage
Use "GoPage" to switch between pages in CSI. Example: in the below CSI setup, there are two pages, one called "Home" being used for more day-to-day duties, and another page where the surfaces are specifically configured for a more "Mix" oriented workflow. 

The pages are already setup in CSI's preferences, and I've assigned buttons on surface to switch between Pages. This is similar to GoZone, but can impact multiple surfaces in CSI.

````
Zone "Buttons|"
	Previous 	GoPage "Home"
	Next 		GoPage "Mix"
ZoneEnd
````