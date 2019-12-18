[typedoc-github-wiki](../README.md) › [Globals](../globals.md) › [UserEntity](userentity.md)

# Class: UserEntity

User entity

## Hierarchy

* **UserEntity**

## Implements

* [User](../interfaces/user.md)

## Index

### Constructors

* [constructor](userentity.md#constructor)

### Properties

* [firstName](userentity.md#firstname)
* [lastName](userentity.md#lastname)

### Methods

* [fullName](userentity.md#fullname)

## Constructors

###  constructor

\+ **new UserEntity**(`firstName`: string, `lastName`: string): *[UserEntity](userentity.md)*

Defined in user-entity.ts:16

Initialize a new user

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`firstName` | string | the first name |
`lastName` | string | the last name  |

**Returns:** *[UserEntity](userentity.md)*

## Properties

###  firstName

• **firstName**: *string*

Defined in user-entity.ts:11

The first name of the user

___

###  lastName

• **lastName**: *string*

Defined in user-entity.ts:16

The last name of the user

## Methods

###  fullName

▸ **fullName**(): *string*

Defined in user-entity.ts:32

get the full name of the user `[first name] [last name]`

**Returns:** *string*

full name
