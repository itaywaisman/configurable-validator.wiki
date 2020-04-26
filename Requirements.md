# Clients
1. Front-end clients written in javascript
2. Back-end clients written in nodejs

# High level requirements
* Validating an item or a collection of items.
  * Each item in the collection must meet the configurable constraints.
    * A constraint can be applied for the item as a whole, or one of it's properties.
    * Examples for constraints: has a property, property is in a range, property is formatted as follows, etc.
  * The collection itself must meet the configurable collection constraints.
    * Examples for constraints: uniqueness, collection is of size, each item in the collection meet a given constraint.
  * Some items or collections should be validated only if a given condition is met.
  * Some constraints depend on external data.
    * Example: validate collection of addresses using an external collection of city and street names.
* Constraint's implementation can be provided by the user.
* The items are dynamically structured, which means some will have different structure then others.
* The collection and items will be provided via json.

# Technical requirements
* The solution shall be written as a javascript library, so the given clients can interface with it easily.
* The data to be validated and the external data is passed using json.
* The validation mechanism will support various objects and thus must be configurable.
  * The configuration will be user-friendly and readable.
  * The configuration will enable the user to specify what external data to use on a specific constraint.
* The constraints can be applied to any property on the object given, thus a property "path" in the object must be given.
  * The property path syntax will enable the user to access the object itself as a whole (not one of it's properties)
  * The property path syntax will enable the user to access it's parent object in the hierarchy.
* The constraints given by the user will be provided as javascript modules