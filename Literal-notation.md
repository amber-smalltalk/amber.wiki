note from the ML, 22th April 2014

## Example

   {
        #{'x' -> 0. 'y' -> 50}.
        #{'x' -> 50. 'y'-> 50}.
        #{'x' -> 50. 'y' -> 0}.
        #{'x' -> 0. 'y'-> 0}
       "<<< IMPORTANT no dot after last collection here because of a parser problem"
    }

gives

     an Array (a HashedCollection ('x' -> 0 , 'y' -> 50) a HashedCollection ('x' -> 50 , 'y' -> 50) a HashedCollection ('x' -> 50 , 'y' -> 0) a HashedCollection ('x' -> 0 , 'y' -> 0)) 


Or

    #{'fill' -> '#bada55'.  'stroke' -> '#000'. 'strokeWidth' -> 5} 

gives 

    a HashedCollection ('fill' -> '#bada55' , 'stroke' -> '#000' , 'strokeWidth' -> 5)    


