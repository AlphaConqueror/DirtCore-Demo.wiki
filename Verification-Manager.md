### Index

* [Verification](#verification)

___

# Verification

Links Discord and Minecraft accounts to each other.

The verification data is structures the following way:

* **Discord User ID**: The discord user id as a `long`.
* **Unique ID**: The UUID of the related Minecraft account. Will be `NULL` in case there is no related account.
* **Code**: The 6 character long `string` associated with the verification, taken from the
  alphabet `[0123456789ABCDEF]`, e.g. `B060E6`. Will be `NULL` in case of a successful link.
* **Timestamp**: the exact time a code has generated on or a user has been successfully linked.