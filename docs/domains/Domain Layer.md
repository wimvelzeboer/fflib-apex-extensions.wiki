The domain is one of the three core layers of the [Separation of Concern](https://martinfowler.com/eaaCatalog/domainModel.html) design pattern.
It is a wrapper around a list of objects and it contains both data and behavior. 

The only concern/context known to the behavior is the List of objects the domain encapsulates. It is not aware of anything outside the domain, so there are no references to other classes or object types besides the classes it is extended from.

The behavior part of the domain only has four types of methods; 
1. [Getters](#getters) - Retrieve information for the objects inside the domain
1. [Setters](#setters) - Change data on the objects in the domain
1. [Selectors](#selectors) - Select a subset of records based on criteria and returns another domain with the result
1. [Business logic](#business-logic) - a collection of calls to its getters, setters and selectors

**A graphical overview**
```
 +--- Domain ------+
 | +-------------+ | 
 | | List< ... > | |
 | +-------------+ |
 |                 |
 | Getters   ----- | ----- >   Set<...>   /   List<...>   /   Map<..., ...>
 |                 |
 | Setters   <---- | ------    data/value in the most primitive form
 |                 |
 | Selectors ----- |----------------  >  +--- Domain ------+
 +-----------------+                     | +-------------+ | 
                                         | | List< ... > | |
                                         | +-------------+ | 
                                         |                 |
                                         | Getters         |
                                         | Setters         |
                                         | Selectors       |
                                         +-----------------+ 
```

### Basic rules
- The getter, setter and seletor methods always targets (iterate over) all the records the domain contains.
- The domain is not aware of other (S)ObjectType than its own,<br/>
Even when dealing with relationships, to the domain the relationship is just a field with an Id.
- It is not aware of other classes, with the exception for a constant class of the same (S)ObjectType as the domain.

### Naming convention

A domain class name is written in the plural form of the (S)ObjectType, 
e.g. 'Accounts' for the SObjectType `Scheme.Account`, 
or 'CustomerDetails' for the data-class `CustomerDetail` 

### Domain Template

*Interface*
```apex
public interface IAccounts extends fflib_ISObjects
{
    // all method signatures go here
}
```
The interface is extended from [`fflib_ISObjects`](https://github.com/apex-enterprise-patterns/fflib-apex-common/blob/master/sfdx-source/apex-common/main/classes/fflib_ISObjects.cls)
and inherits the three core methods `getRecords`, `getRecordIds` and `getSObjectType`.

*Implementation*
```apex
public with sharing class Accounts
        extends SObjects
        implements IAccounts
{
    // Class constructor
    @TestVisible
    private Accounts(List<SObject> records)
    {
        super(records, Schema.Account.SObjectType);
    }

    // Method to create new domain instances via record Ids
    public static IAccounts newInstance(Set<Id> ids)
    {
        return (IAccounts) Application.Domain.newInstance(ids);
    }

    // Method to create new domain instances via records
    public static IAccounts newInstance(List<SObject> records)
    {
        return (IAccounts) Application.Domain.newInstance(
                records,
                Schema.Account.sObjectType
        );
    }
    
    // Getter Methods
    
    // Selector Methods
    
    // Setter Methods

    // Sub-class constructor
    public class Constructor implements fflib_IDomainConstructor
    {
        public fflib_IDomain construct(List<Object> objectList)
        {
            return (fflib_IDomain) new Accounts((List<SObject>) objectList);
        }
    }
}
```
The implementation class is extended from `SObjects` as this domain contains a SObjectType, if it were to contain a data-class it should be extended from `Objects`.
This class contains three constructor types. One class constructor method accepting a list of SObjects, two methods to create new instances, and a sub-class named Constructor to permit the dynamic creation of the Domain class by the Application class.

Notice that the class constructor method is private, to prevent direct instantiation from outside the domain itself with the exception for unit tests. Having this constructor set to private will force the use of the Application class to create domain instances. This is to make sure that when you register a mock of a domain that it will always be used.  

The two static methods `newInstance` are the main points to create a new instance of the domain class implementation.

*Usage*
```
IAccounts domain = Accounts.newInstance(Ids);
// or
IAccounts domain = Accounts.newInstance(recordList);
```

## Getters
The getter methods retrieve information from the list of object the domain contains.

## Setters

## Selectors

## Business Logic