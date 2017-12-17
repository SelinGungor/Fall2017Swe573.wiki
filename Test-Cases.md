### Deepyou Test Cases

 

#### 1-) Verify users are able login with their twitter account credentials   

 

**Given** I am on deepyou home page   
**When** I click Login with twitter button   
**And** I enter my twitter credentials   
**Then** I should be able to login      

 

#### 2-) Verify users are able to logout    


**Given** I logged in the system with my credentials    
**When** I click logout   
**Then** I should logged out screen    


#### 3-) Verify users are not able to login application when they provide incorrect credentials    


**Given** I am on deepyou home page   
**When** I click Login with twitter button    
**And** I enter invalid credentials    
**Then** I should not be able log in the application     

 

#### 4-) Verify start date is mandatory for Analyse    

**Given** I logged in the application    
**When** I click Analyse button    
**Then** I should see “please select start date” message    
 

#### 5-) Verify end date is mandatory

**Given** I logged in the application     
**When** I select start date     
**And** click Analyse button    
**Then** I should see “please select end date” message     


#### 6-) Verify users are able to see their emotional analyse when they select start date and end date   

**Given** I logged in the application    
**When** I select start date    
**And** I select end date    
**And** I click Analyse     
**Then** I should be able to see my analyse results    

