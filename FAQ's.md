**Will this remove admin rights from any other accounts on my clients?**
> _No, when the user requests temporary admin rights a plist is generated on the local system storing any existing admin accounts that were already there. When the admin rights are revoked for the user, that plist is checked and the accounts listed are skipped._

**What happens if the user creates a local admin account?**
> _When the users admin rights are revoked we also check if any other admin accounts have been created since the permissions were requested. If any new admin accounts are found, the admin permissions will be revoked for those accounts as well._

**What happens if the user changes our organizational admin account?**
> _As part of the workflow, when the users admin rights are revoked we will check any specified orgAdmin accounts to ensure the "known" password hasn't changed. If it has, we'll reset the password on the account to the "known" password provided in the script._
