# React Component Hierarchy 

###  Functional Component Hierarchy 
* Root  
   * App  
      * Nav Bar  
      * Main Page  
      * Footer    

# NavBar  
* NavBar  
   * Components  
      * SessionButtonsContainer + SessionButtons  
          * State: session   

Note: All other components will be rendered inside Main Page   

# Events 

* LandingPageContainer 
    * EventIndexContainer + EventIndex    
    * EventSearchContainer + EventSearch 
      * Route: /#/internal-login 
      * State: events 
         * Components: 
             * EventIndexItem 
             * EventSearchIndex 
             * State: events[:id], ui  

* EventShowContainer + EventShow  
   * Route: /#/events/:eventsId  
   * State: event, ui   

* EventRegistrationFormContainer + EventRegistrationForm  
   * Route: /#/events/:eventId/register 
   * State: event, user, ui 

* BrowseEventPageContainer 
   * BrowseEventIndexContainer + EventIndex 
         * Component:  
            * EventIndexItem
            * State: event, ui   
   * SearchHelperContainer + SearchHelperIndex 
         * Component:  
             * SearchHelperIndexItem   
             * state: event, ui   
   * Route: /#/events 

* CreateEventFormContainer + CreateEventForm 
   * Route: /#/events/new  
   * state: user, ui 

# Users 

* ProfilePageContainer
    * Route: /#/users/:userId   
    * Nested Containers Available on Click: 
         * UpcomingEventIndexContainer + UpcomingEventIndex 
         * SavedEventIndexContainer + SavedEventIndex 
             * Component:    
                  * SavedEventIndexItem
         * PastEventIndexContainer + PastEventIndex 
         * LiveEventIndexContainer + LiveEventIndex 
         * PastLiveEventIndexContainer + PastLiveEventIndexContainer 
   * State for the Above: events[id], ui 

* ProfileFormContainer + ProfileForm 
   * Route: /#/users/userId/edit 
   * State: user, ui   

# Session 
* SessionFormContainer 
    * Component: 
       * InitialSessionForm 
          * Route: /#/login 
       * ReutrningUserSessionForm 
          * Route: /#/signin 
          * State: errors.signin 
       * NewUserSessionForm 
          * Route: /#/signup 
          * State: errors.signup 
  
