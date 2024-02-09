# Wasspord.cs
### private static Dictionary<Account, string> Accounts
Contains website location and username (as a 2 parts of a key) and password (as a value).
### private struct Account
Used to combine the website location and username into a singular key for the above dictionary.
### private static string Key, private static byte[] Bytes
Used for Key and IV when encrypting and decrypting passwords via AES.
### public static void AddAccount(string location,, string username, string password)
Adds an account to the Account dictionary containing the website location, username, and password. If a duplicate account exists, it does not insert it into the dictionary.
### public static void UpdatePassword(string location,, string username, string password)
Updates an account's password in the Account dictionary by looking for its key, website location and username. If the account doesn't exist, it does nothing.
### public static void DeleteAccount(string location, string username)
Deletes an account in the Account dictionary by looking for its key, website location and username. If the account doesn't exist, it does nothing.
### public static void Save(string location, string filename)
Saves information from Account dictionary in a readable way for Load() to a specified file in a specified location. The two part key and value are divided by |'s in the saved file. Can support other files than just .Wasspord if it was altered to do so via the GUI for saving/loading.
### public static void Load(string location, string filename)
Clears the dictionary to prevent duplicate errors, and then loads from a previously saved file containing the account dictionary, reading through the file and adding the two part key of website location and username and its value of password between the |'s. Can support other files than just .Wasspord if it was altered to do so via the GUI for saving/loading.
### public static string Display()
Returns every entry in Account dictionary, decrypting the password for display via the Decrypt function, which is documented below.
### public static string Encrypt(string password)
Encrypts a password to a Base64 string using a IV and Key. Can be decrypted by Decrypt.
### public static string Decrypt(string password)
Decrypts a password form a Base64 string to a UTF-8 standard string by using aforementioned IV and Key.
### public static string GeneratePassword(int attempt)
Returns a generated password by randomly appending letters from const string characters to a StringBuilder 16 times. 16 characters with random characters while isn't easy to remember, tends to be optimally better for account security. Displayed via the GUI in the program. The program aims to give you a unique password, and will recursively call itself up to a specific point by passing what attempt it's on as a parameter. The program will only try to give you a unique password on the first 10 attempts, afterwards to prevent program slowdown it will begrudgingly give a password used before.
### public static void Reset()
Resets the Account dictionary. Used when making a New file and when a file is being Loaded via Load.
