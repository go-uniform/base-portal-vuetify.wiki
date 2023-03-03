# Overview
Our repository is a central interface, or set of functions, through which our domain entity records may be stored and managed. We have standardized this interface in order to make components and pages highly reusable to maximize Rapid Application Development (RAD) principles.

## Define The Entity Name
The entity name is used internally when referencing any meta data pertaining to the given entity like language translation key phrases.
This is simply the name of the entity in camel casing, for example `User Roles` would have an entity name of `userRoles`.
```
const entity = 'userRoles';
```

## Define The Entity Slug
The entity slug is used externally when calling the server-side RestFul API endpoint.
This is simply the name of the entity in kebab casing, for example `User Roles` would have an entity slug of `user-roles`.
**Note** that the RestFul API must abide to our Uniform API Standard Definition in order to work correctly.
```
const slug = 'user-roles';
```

## Define The Entity Model
The entity model is used to encapsulate the data of individual entity records.
It should normally have at least `id: string`, `modifiedAt: Date` and `createdAt: Date` fields.
All fields must use camel casing for the naming convention, and types must be defined for each field.
```
export interface UserRole {
  id: string;
  status: string;
  name: string;
  description: string;
  super?: boolean;
  modifiedAt: Date;
  createdAt: Date;
}
```
_**Note** that we export the model for public reference/consumption._

## Define The Repository

```
const repository = new Repository<UserRole>(slug, {}, {});
```

### Add Fields

#### Example Enumeration Field
```
repository.addField('status', {
  type: EnumValueType.Enumeration,
  defaultValue: 'pending',
  values: [
    'pending',
    'approved',
    'rejected',
  ]
});
```

#### Example Text Field
```
repository.addField('name', {
  type: EnumValueType.Text,
});
```

#### Example TextArea Field
```
repository.addField('description', {
  type: EnumValueType.TextArea,
  optional: true,
});
```

#### Example Boolean Field
```
repository.addField('super', {
  type: EnumValueType.Boolean,
  hint: `$vuetify.${entity}.hints.super`,
});
```

#### Example Attributes Field
```
repository.addField('permissions', {
  type: EnumValueType.Attributes,
  attributeRepository: permissions,
});
```

### Set Headers
```
repository.setHeaders([
  'status',
  'name',
  'description',
  'super',
  {
    fieldKey: 'createdAt',
    align: EnumHeaderAlign.End,
  },
]);
```

### Add Sections
```
repository.addSection(
    new Section(`$vuetify.${entity}.sections.general`, [
      'id',
      'status',
      'name',
      'description',
      'super',
      'modifiedAt',
      'createdAt',
    ])
);
```

### Define All Custom Bulk Actions
```
repository.bulkActions = [
  {
    color: 'error',
    icon: 'mdi-delete',
    title: '$vuetify.entityList.delete',
    key: 'delete'
  }
];
```

### Export Repository Definition
We need to export the repository for public reference/consumption, this is so that other code routines may import our newly created repository for their own usage.
```
export const userRoles = repository;
```