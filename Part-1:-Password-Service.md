### Overview
In part 1, we are asked to store a salted hash of the the user's password, along with the salt used to generate the hash. When the user attempts to authenticate a password, it is checked for validity by generating the hash of the password wit the salt, and compares it to the hash already stored.

