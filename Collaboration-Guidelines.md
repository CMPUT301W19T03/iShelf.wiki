Pull requests to Master require 2 reviews by others! This is strictly enforced by GitHub. No exceptions to this.

No direct committing to Master.

Comments above each method explaining the purpose of the method and the logic.

To get the logged-in user username use the following code: 
`String username = getSharedPreferences("UserPreferences", Context.MODE_PRIVATE).getString("username", "TestUsername");`
(The second parameter "TestUsername" is the default if there is no saved username)