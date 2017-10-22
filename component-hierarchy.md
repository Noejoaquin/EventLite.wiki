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

* LandingPageContainer + EventIndex 
    * Route: /#/internal-login 
    * State: events 
    * Components: 
       * EventIndexItem 
           * State: events[:id], ui  

* ProfilePageContainer
    * Route: /#/users/id   
    * Nested Containers Available on Click: 
         * UpcomingEventIndexContainer + UpcomingEventIndex 
         * SavedEventIndexContainer + SavedEventIndex 
             * Component:  

                   * SavedEventIndexItem
         * PastEventIndexContainer + PastEventIndex 
         * LiveEventIndexContainer + LiveEventIndex 
         * PastLiveEventIndexContainer + PastLiveEventIndexContainer 
         *State for the Above: events[id], ui 

