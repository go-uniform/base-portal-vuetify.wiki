# Repositories
Our repository is a central interface, or set of functions, through which our domain entity records may be stored and managed. We have standardized this interface in order to make components and pages highly reusable to maximize Rapid Application Development (RAD) principles.

## Define an entity name
The entity name is used internally when referencing any meta data pertaining to the given entity like language translation key phrases.
This is simply the name of the entity in camel casing, for example "User Roles" would have an entity name of "userRoles".
```
const entity = 'userRoles';
```

## Define an entity slug
The entity slug is used externally when calling the server-side RestFul API endpoint.
This is simply the name of the entity in kebab casing, for example "User Roles" would have an entity slug of "user-roles".
**Note** that the RestFul API must abide to our Uniform API Standard Definition in order to work correctly.
```
const slug = 'user-roles';
```

## Define the entity model
The entity model is used to encapsulate the data of individual entity records.
It should normally have at least "id: string", "modifiedAt: Date" and "createdAt: Date" fields.
All fields must use camel casing for the naming convention, and types must be defined for each field.
```
export interface IUserRole {
  id: string;
  status: string;
  name: string;
  description: string;
  super?: boolean;
  modifiedAt: Date;
  createdAt: Date;
}
```

## Define the repository
<what is the standard structure of a the repository models>