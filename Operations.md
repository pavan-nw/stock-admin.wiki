**Operations**

**Create**
1. Shop profile creation
2. User creation
3. Product creation
4. Daily stock creation

**Update**
1. Shop profile update (other than id and code)
2. User update 
3. Product update - rare
   * Daily stock update
4. Daily stock update

**Delete**
1. User deletion
2. Product deletion (soft delete) - rare
   * Daily stock deletion (soft delete)
3. Daily stock deletion - Not allowed
 
**QUESTIONS**
1. Deleting of product is required?
   
   Answer: This very very corner cases only when any product info is totally wrong or some clean up to remove not running product, so the decision is to not to allow this.

2. Daily stock update of previous dates is allowed or not?
   
   Answer: Though the create\update of previous stocks is a valid use-case, this can be handled by a `stock entry` with correct date order i.e stock entry of current date should not be done before its previous dates. 

   * Again this is also a rare case but may happen - Need to block
   * Or handle it by writing some extra custom code, assuming the difference between previous and current date is not too long.

3. Daily stock deletion is required?
   
   Answer: Not allowed



