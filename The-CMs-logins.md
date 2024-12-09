> [!CAUTION] 
> This page is WIP or not fully finished. 

# Introduction to the CMs logins

Hello again fellow VAIIYA Trustees and THE FINALS contestants! 
Welcome to The CMs Logins page! here, you will see what password system I use, how I got it to work, and see the code inside! 


# Into the CMs logins verse! 

> [!IMPORTANT]
> First up! Reminders! That this page is an extension of the [commands](https://github.com/T342guy/VAIIYA-terminal/wiki/Commands) page! 
>
> Second up! the examples in this entire page will share the same skeleton code, with minor startup differences. (that I will also show too <3) 


## The password system!
 
> [!NOTE] 
> The password hashing library I used was [Bcrypt](https://www.geeksforgeeks.org/hashing-passwords-in-python-with-bcrypt/) 


Alright! lettuce (￣y▽,￣)╭  start! 

as usual, lettuce start with a mermaid diagram of the functions! then explain everything else in *DETAIL*! (。_。)

```mermaid
flowchart TD 

CM_login_command_sent --> open_password_prompt

open_password_prompt --> userpassword_input
userpassword_input --> bcrypt_encrypt_userpassword
bcrypt_encrypt_userpassword --> userpassword_result
userpassword_result --> bcrypt_hashcheck


real_passwordhash --> bcrypt_hashcheck

bcrypt_hashcheck --> does_hash_match? 


does_hash_match? --> user_passwordhash_MATCHES
does_hash_match? --> user_passwordhash_DOES_NOT_MATCH


user_passwordhash_MATCHES --> allow_next_code_run

user_passwordhash_DOES_NOT_MATCH --> return_to_main
```

> [!IMPORTANT] 
> Do note, that I do not exactly know how Bcrypt works, but this is what the password system is doing in VAIIYA Terminal 