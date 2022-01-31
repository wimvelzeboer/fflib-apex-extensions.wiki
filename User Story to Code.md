# AEP Training 1
Basics about Separation of Concern and the Apex Enterprise Patterns

## Contents

- [Separation of Concern](#separation-of-concern)
    - [Domain](#domain)
    - [Selector](#selector)
    - [Service](#service)
- [Hands on session](#hands-on-session)
    - [The user story](#the-user-story)
    - [Write the feature test](#feature-test)
    - [Implement the high level business logic](#implement-the-high-level-business-logic)
        - [Creation of Service Layer](#create-service-layer-logic-for-accounts)
        - [Create Implementation of Service Layer](#create-implementation)
        - [Write high level business logic](#write-high-level-business-logic)
    - [Implement low level business logic](#implement-low-level-business-logic)
        - [Create Accounts domain implementation](#create-accounts-domain-implementation)
        - [Create Contacts domain implementation](#create-contacts-domain-implementation)
        - [Create Contacts selector implementation](#create-contacts-selector-implementation)
    - [Add business logic trigger points](#add-business-logic-trigger-points)
        - [Create Trigger](#create-trigger)
    - [Refactoring](#refactoring)
- [Resources](#resources)
    

## Separation of Concern

### Domain

![Domain](images/domain.png)

The domain is a wrapper around a list of objects and contains methods to;

- *Getters* - Retrieve information for the objects inside the domain
- *Setters* - Change data on the objects in the domain
- *Selectors* - Select a subset of records based on criteria

**IMPORTANT**

The domain should not be aware of any other class or object besides itself.
Object inside the list contained by the domain can change, 
but the list will always contain the same objects.

**Example methods**
```apex
// returns a list with all the Account names of the objects in the domain
List<String> getAccountNames();

// changes the ShippingCountry on all objects in the domain to the provided value
void setShippingCountry(String countryName);          

// create a new instance of the same domain but only with those objects matching the provided value for ShippingCountry
Accounts selectByShippingCountry(String countryName); 

// returns a set of all the object Ids 
Set<Id> getRecordIds();
```

### Selector

![Selector](images/selector.png)

The purpose of the selector is to retrieve data from a source and return it.
The source can be a;
 
- Database; __c, __mdt, etc
- Platform cache
- Runtime memory
  
**IMPORTANT**

selector methods always accept arguments in bulk. The arguments are typically primitive variables in lists or sets.  
  
**Example methods**
```apex
// returns a list of Account objects where the shipping country is in the provided list
List<Account> selectByShippingCountry(Set<String> countryNames);
``` 

### Service

![Service](images/service.png)

The service layer contain the high level business logic. 
It is a shared point of execution for the logic. 


**IMPORTANT**

Use method overloading to enable different parts of the source to call the same logic,
even when they do not have the same set of information available, e.g.; Records VS RecordIds

The overloaded methods are typically used to gather the required input,
if the caller method doesn't have that information yet.

**Example methods**
```apex
void doSomething(Set<Id> idSet);
void doSomething(List<Account> records);
void doSomething(Accounts accounts);
void doSomething(fflib_ISObjectUnitOfWork unitOfWork, Accounts accounts);
```  
# Where should what go
The biggest challenge is to know where to write the code, 
here a few of the guidelines are described that will help you with this.

## Split business logic
First thing is to split the business logic into; WHEN, WHAT and HOW.

|  |  |
|:---|:---|
| When | Controllers, WebServices, Queueable, Scheduleable |
| What | Service layer |
| How  | Domain layer |

## Service layer rules
A service layer class/method should;

- not be aware of SObjectType and SObjectFields
    - they should only handle primitive variables or data containers/classes  (DTO's)

# Hands on Session
This training will take you step by step through a simple user story. 
It shows you how to develop that using the Separation of Concerns principle 
with the Apex Enterprise Patterns.

The described user story is very simple, 
in fact it is so simple that you can resolve it without writing code.
But for the sake of this training we will use code.

- GIVEN an account with contact records
- WHEN the ShippingCountry is changing on the account record 
- THEN the country should be copied to the MailingCountry field on all the child contacts of that account

## The User story 

    
## Feature test 
In this training we will develop our code using the Test Driven Development principles. 
The benefit of this is that you always know where you need to continue if you left off for a cup of coffee
or suddenly end up in a long discussion with a colleague.
You just run the test and voilà.
It will guarantee you that you have a very high code coverage
and will have it very easy when you ever have to do some refactoring. 

Let's create our feature test class file `AccountFeatureTest` (use the template `Unit Test Class`).

<img src="images/new-file-accountfeaturetest.png" align="left" height="251" width="329" />

```apex
@IsTest
private class AccountFeatureTest
{
    @IsTest
    static void testBehavior()
    {
//      GIVEN an account with contact records
//      WHEN the ShippingCountry is changing on the account record
//      THEN the country should be copied to the MailingCountry field on all the child contacts of that account
    }
}
```

### Let's create our test data
>  :sparkles: Use Live-Template: **new** for new variable, **nl** for new list and **n** for new object
```apex
// GIVEN an account with contact records
Account account = new Account(Name = 'Test');
insert account;

List<Contact> contacts = new List<Contact>
{
        new Contact(LastName = 'John', AccountId = account.Id),
        new Contact(LastName = 'Jack', AccountId = account.Id),
        new Contact(LastName = 'Jill', AccountId = account.Id)
};
insert contacts;
```

### Write the test execution
>  :sparkles: Use Live-Template: **st** for start & stop test

>  :sparkles: Use Camel-Case typing:  SC => ShippingCountry

>  :sparkles: Use short-key SHIFT+CMD+RETURN to complete code line with ';'

```apex
//  WHEN the ShippingCountry is changing on the account record
System.Test.startTest();
account.ShippingCountry = 'Holland';
update account;
System.Test.stopTest();
```
Always embed the test execution inside a startTest and stopTest
to make sure the limits are checked in a proper manner.

### Do the Assertions

>  :sparkles: Use Live-Template: **sqv** to create the SOQL statement to a List

>  :sparkles: Use Live-Template: **sa** for System.assert(...)

>  :sparkles: Use Live-Template: **sae** for System.assertEquals( expected, actual, message)

>  :sparkles: Use Live-Template: **iter** to create a for loop

```apex
// THEN the country should be copied to the MailingCountry field on all the child contacts of that account
List<Contact> results = [SELECT MailingCountry FROM Contact WHERE AccountId=:account.Id];
System.assert(results.size() == 3);
for (Contact result : results)
{
    System.assertEquals('Holland', result.MailingCountry, 'Whoops country not updated');
}
```

**IMPORTANT**
- Always validate that you have the right amount of records.
- Add assertion messages where useful

### Do some Refactoring
- String 'Holland' appears twice, prone to typos. Refactor to static constant. 
  
> :sparkles: use Live-Template **ALT + CMD + C**

### Run the test

:tada: Whoohoo, we have ourselves a failing test and some work to do.

```apex
@IsTest
private class AccountFeatureTest
{
    private static final String HOLLAND = 'Holland';

    @IsTest
    static void testBehavior()
    {
//      GIVEN an account with contact records
        Account account = new Account(Name = 'Test');
        insert account;

        List<Contact> contacts = new List<Contact>
        {
                new Contact(LastName = 'John', AccountId = account.Id),
                new Contact(LastName = 'Jack', AccountId = account.Id),
                new Contact(LastName = 'Jill', AccountId = account.Id)
        };
        insert contacts;

//      WHEN the ShippingCountry is changing on the account record
        System.Test.startTest();
        account.ShippingCountry = HOLLAND;
        update account;
        System.Test.stopTest();

//      THEN the country should be copied to the MailingCountry field on all the child contacts of that account
        List<Contact> results = [SELECT MailingCountry FROM Contact WHERE AccountId=:account.Id];
        System.assert(results.size() == 3);
        for (Contact result : results)
        {
            System.assertEquals(HOLLAND, result.MailingCountry, 'Whoops country not updated');
        }
    }
}
```


## Implement the high level Business logic
Now we have to look at the user story again
and try to understand what the high level business logic is.

     GIVEN an account with contact records
     WHEN the ShippingCountry is changing on the account record
     THEN the country should be copied to the MailingCountry field on all the child contacts of that account

The high level logic is usually part of **THEN** in the user story.

In this case we primarily have Account records, 
so we should create a method on the Service layer for Accounts; `AccountsService`

### Create Service Layer logic for Accounts

Now we can create a new Interface for AccountsService methods named `AccountsService`
and think of a proper name for this business logic, e.g.; `copyShippingCountryToContacts`
<div>
<img src="images/new-file-accountsservice.png" align="left" height="164" width="325" >
</div>


### Write high level business logic
Business logic is best written in the form of a TO paragraph.
That can help you to bring order and structure.

    TO copy Shipping Country to Contacts
    WE get the Shipping Country for each account
    THEN set the Mailing country on the contacts for each Account
    AND send the changed records to the database

Ideally this paragraph **is written while refining** the user-story.
It will give you a clear view what needs to be done **on high level**.
Then is will be **easy to estimate** the effort in completing the user-story.
Otherwise, the estimating of user-stories becomes more like guessing.

This To paragraph represents the logic on a high level of abstraction.
Every line in the paragraph can be seen as a single method call
performing logic at a lower abstraction level.

**Translate TO paragraph to code**

The first line should be more or less reflecting the method name,
the lines after that will become method calls.

Now copy the To Paragraph into the method on the Service Layer.


```apex
public class with sharing AccountsServiceImpl
{
    public void copyShippingCountryToContacts()
    {
//      TO copy Shipping Country to Contacts
//      WE get the Shipping Country for each account
//      THEN set the Mailing country on the contacts for each Account
//      AND send the changed records to the database
    }
}
```
Then translate every line of the method into syntax of your code.

```apex
    public void copyShippingCountryToContacts(fflib_ISObjectUnitOfWork unitOfWork, IAccounts accounts, IContacts contacts)
    {
//      TO copy Shipping Country to Contacts        
//      we get the Shipping Country for each account
        Map<Id, String> shippingCountryById = accounts.getShippingcountryById();
        
//      THEN set the Mailing country on the contacts for each Account
        contacts.setMailingCountryByAccountId(shippingCountryById);
        
//      AND send the changed records to the database       
        unitOfWork.registerDirty(contacts.getRecords());
    }
```



As we define the method we use method overloading to create multiple entry points for the logic.
In that manner different points in our source code can call this logic with slightly different arguments,

> Sometimes methods already have the records, others only have their Ids. Use method overloading to resolve this.

```apex
public class with sharing AccountsServiceImpl implements IAccountsService
{ 
```

```apex
public interface IAccountsService
{
    void copyShippingCountryToContacts(Set<Id> idSet);
    void copyShippingCountryToContacts(List<Account> records);
    void copyShippingCountryToContacts(List<Account> records, List<Contact> contacts);
    void copyShippingCountryToContacts(IAccounts accounts);
    void copyShippingCountryToContacts(IAccounts accounts, IContacts contacts);
    void copyShippingCountryToContacts(fflib_ISObjectUnitOfWork unitOfWork, IAccounts accounts);
    void copyShippingCountryToContacts(fflib_ISObjectUnitOfWork unitOfWork, IAccounts accounts, IContacts contacts);
}
```

We typically create these multiple entry points;
- Set of key identifiers e.g.; Ids
- List of the objects or records;  `List< x >`
- A domain class with a list of objects
- A domain and unitOfWork. Useful when the business logic is part of a bigger context with a single commit to the database. 

-------------

#### Resolve issues

The domain class `Accounts` is missing, 
lets create one by setting the pointer on the `Accounts` reference that highlights in red 
and click ALT+ENTER then select "create Interface".
We leave that class empty for now and come back to that later.

Save and push everything to your Scratch Org.

### Create implementation
Now we are ready to write the actual high level business logic in code.
Let create an implementation for the Accounts Service Layer named `AccountsServiceImpl`.

<div>
<img src="images/new-file-accountsserviceimp.png" align="left" height="164" width="325" >
</div>

```apex
public with sharing class AccountsServiceImpl implements IAccountsService
{
}
```

**Create method implementations**

>  :sparkles: Use short-key  CTRL + I 

<div>
<img src="images/implement-accountsservice-methods.png" align="left" height="211" width="364" >
</div>


```apex
public with sharing class AccountsServiceImpl implements IAccountsService
{
    public void copyShippingCountryToContacts(Set<Id> idSet)
    {
    }

    public void copyShippingCountryToContacts(List<Account> records)
    {
    }
    
    public void copyShippingCountryToContacts(List<Account> accounts, List<Contact> contacts)
    {
    }

    public void copyShippingCountryToContacts(IAccounts accounts)
    {
    }
    
    public void copyShippingCountryToContacts(IAccounts accounts, IContacts contacts)
    {
    }

    public void copyShippingCountryToContacts(fflib_ISObjectUnitOfWork unitOfWork, IAccounts accounts, IContacts contacts)
    {
        ...
    }
}
```

**Write method overloads**
```apex
public with sharing class AccountsServiceImpl implements IAccountsService
{
    public void copyShippingCountryToContacts(Set<Id> idSet)
    {
        copyShippingCountryToContacts(
                (IAccounts) Application.Domain.newInstance(idSet)
        );
    }

    public void copyShippingCountryToContacts(List<Account> records)
    {
        copyShippingCountryToContacts(
                (IAccounts) Application.Domain.newInstance(records)
        );
    }

    public void copyShippingCountryToContacts(IAccounts accounts) 
    {
        IContacts contacts = (IContacts) Application.Domain.newInstance(
                ((IContactsSelector) Application.Selector.newInstance(Schema.Contact.SObjectType))
                        .selectByAccountId(accounts.getRecordIds())
        );
        copyShippingCountryToContacts(accounts, contacts);
    }
    
    public void copyShippingCountryToContacts(IAccounts accounts, IContacts contacts)
    {
        fflib_ISObjectUnitOfWork unitOfWork = Application.UnitOfWork.newInstance();
        copyShippingCountryToContacts(unitOfWork, accounts, contacts);
        unitOfWork.commitWork();
    }

    public void copyShippingCountryToContacts(fflib_ISObjectUnitOfWork unitOfWork, IAccounts accounts, IContacts contacts)
    {
        ...
    }
}
```
In this code snippet you see that the unit of work is part of a separate method.
That is done to allow the business logic to be executed as part of something bigger
with just a single unitOfWork transaction.

**Resolve dependencies
The Application class is missing, lets create it.

>  :sparkles: Use short-key  ALT + ENTER and select "create class"

```apex
public with sharing class Application
{
    private static fflib_IAppBindingResolver bindingResolver = new fflib_AppBindingResolver();

    public static final fflib_IUnitOfWorkFactory UnitOfWork =
            new fflib_ClassicUnitOfWorkFactory(
                    new List<SObjectType>
                    {
                            Schema.Account.SObjectType,
                            Schema.Contact.SObjectType
                    }
            );

    public static final fflib_IServiceFactory Service =
            new fflib_DynamicServiceFactory(bindingResolver)
                    .setSharingMode(fflib_SharingMode.WithSharing);

    public static final fflib_ISelectorFactory Selector =
            new fflib_DynamicSelectorFactory(bindingResolver);

    public static final fflib_IDomainFactory Domain =
            new fflib_DynamicDomainFactory(bindingResolver, Selector);
}
```

**Resolve broken references**

We can now resolve the broken references, the first one is the call `accounts.getShippingcountryById();`.
Let's create that method on the domain layer interface `IAccounts`.

> :sparkles: Set the cursor on the broken references and
> use the Short-Key **ALT + ENTER**, then select 'Create interface method'

```apex
public interface IAccounts 
        extends fflib_ISObjects
{
    Map<Id, String> getShippingCountryById();
}
```

The next unresolved reference is the domain layer for Contacts.
Go ahead and create a new empty interface class named `IContacts`. 

> :sparkles: Set the cursor on the unresolved reference and
> use the Short-Key **ALT + ENTER**, then select 'Create interface class'

```apex
public interface IContacts
        extends fflib_ISObjects
{
}
```

Now we can create a method signature for `setMailingCountryByAccountId` on the Contacts domain.

> :sparkles: Set the cursor on the unresolved method in AccountsServiceImpl,
> use the Short-Key **ALT + ENTER**, then select 'Create interface method'

```apex
public interface IContacts
        extends fflib_ISObjects
{
    void setMailingCountryByAccountId(Map<Id, String> shippingCountryById);
}
```

Now we have resolved all the broken references of the method `copyShippingCountryToContacts`
in the AccountsServiceImpl. There are only three broken references left on the `getContacts` method.
To resolve those we have to create another interface class for `ContactsSelector`
and a method signature for `selectByAccountId`.
Finally we need to create a method signature for `getRecordIds` on the Accounts Domain.

> :sparkles: Set the cursor on the highlighted `IContactsSelector` in AccountsServiceImpl,
> use the Short-Key **ALT + ENTER**, then select 'Create interface class'

```apex
public interface IContactsSelector
        extends fflib_ISObjectSelector
{
}
```

> :sparkles: Set the cursor on the highlighted `selectByAccountId` in AccountsServiceImpl,
> use the Short-Key **ALT + ENTER**, then select 'Create interface method'

```apex
public interface IContactsSelector
        extends fflib_ISObjectSelector
{
    List<Contact> selectByAccountId(Set<Id> accountsIds);
}
```

Now we completed the high level business logic, 
and it can be push that to the Scratch Org.

The feature test will obviously fail, 
but the source code should compile successfully.  


## Write Unit-Test

```apex
@IsTest
private class AccountsServiceImplTest
{
    @IsTest
    static void testCopyShippingCountryToContacts()
    {
        // GIVEN An account with contacts
        Set<Id> accountIds = new Set<Id>{ fflib_IDGenerator.generate(Account.SObjectType) };
        Map<Id, String> shippingCountryByAccountId = new Map<Id, String> ();
        List<Account> accountRecords = new List<Account>();
        List<Contact> contactRecords = new List<Contact>();

        fflib_ApexMocks mocks = new fflib_ApexMocks();
        IAccounts accountsDomainMock = (IAccounts) mocks.mock(IAccounts.class);
        IContacts contactsDomainMock = (IContacts) mocks.mock(IContacts.class);
        IContactsSelector contactsSelectorMock = (IContactsSelector) mocks.mock(IContactsSelector.class);
        IAccountsSelector accountsSelectorMock = (IAccountsSelector) mocks.mock(IAccountsSelector.class);
        fflib_ISObjectUnitOfWork unitOfWorkMock = new fflib_SObjectMocks.SObjectUnitOfWork(mocks);

        mocks.startStubbing();
        mocks.when(accountsDomainMock.getShippingCountryById()).thenReturn(shippingCountryByAccountId);
        mocks.when(accountsSelectorMock.selectSObjectsById(accountIds)).thenReturn(accountRecords);
        mocks.when(accountsDomainMock.getRecordIds()).thenReturn(accountIds);
        mocks.when(contactsSelectorMock.selectByAccountId(accountIds)).thenReturn(contactRecords);
        mocks.when(contactsDomainMock.getRecords()).thenReturn(contactRecords);
        mocks.stopStubbing();

        Application.Domain.setMock(Schema.Account.SObjectType, accountsDomainMock);
        Application.Domain.setMock(Schema.Contact.SObjectType, contactsDomainMock);
        Application.Selector.setMock(Schema.Contact.SObjectType, contactsSelectorMock);
        Application.UnitOfWork.setMock(unitOfWorkMock);

        // WHEN We copy the shipping country to the contacts
        System.Test.startTest();
        AccountsService.copyShippingCountryToContacts(accountIds);
        System.Test.stopTest();

        // THEN the contact shipping country should be retrieved from the account, set in the contacts and send to the database
        ((IAccounts) mocks.verify(accountsDomainMock)).getShippingCountryById();
        ((IAccounts) mocks.verify(accountsDomainMock)).getRecordIds();
        ((IContactsSelector) mocks.verify(contactsSelectorMock)).selectByAccountId(accountIds);
        ((IContacts) mocks.verify(contactsDomainMock)).setMailingCountryByAccountId(shippingCountryByAccountId);
        ((fflib_ISObjectUnitOfWork) mocks.verify(unitOfWorkMock)).registerDirty(contactRecords);
    }
}
```

## Implement low level business logic
Now we have our high level business logic written
on the `AccountsService` layer class, 
we can write the business logic at a lower level of abstraction. 

The `AccountsServiceImpl` is using the `Application` class to get
instances of;
- Accounts domain,
- Contacts domain,
- Contacts selector


Let's and configure their implementations:

Now we have a few more unresolved objects that we can fix.
We start with the domain implementation for accounts.

### Create Accounts domain implementation
Create a new class named `Accounts`, extend it from the framework domain class `fflib_SObjects2` and implement `IAccounts`.

```apex
public with sharing class Accounts 
        extends fflib_SObjects2
        implements IAccounts
{
    public Accounts(List<Account> records)
    {
        super(records, Schema.Account.SObjectType);
    }

    public class Constructor implements fflib_IDomainConstructor
    {
        public fflib_IDomain construct(List<Object> objectList)
        {
            return (fflib_IDomain) new Accounts((List<SObject>) objectList);
        }
    }
}
```

Add the missing method which are defined by the interface.

> :sparkles: Use the Short-Key **CTRL + I**, then select 'Create interface method'

```apex
    public Map<Id, String> getShippingCountryById()
    {
        return null;
    }
```

Now we can write the logic for the methods.
The logic is quite simple we skip writing another To paragraph.
We also want to utilise the framework, and use the standard getter method `getStringFieldByIdField`.

```apex
public Map<Id, String> getShippingCountryById()
{
    return getStringFieldByIdField(
            Schema.Account.ShippingCountry,
            Schema.Account.Id
    );
}
```

### Create Contacts domain implementation
The next failure when trying to deploy the source is the missing domain class for Contacts.
Create a new class named `Contacts`, extend it from the framework domain class `fflib_SObjects2` and implement `IContacts`.

```apex
public with sharing class Contacts
        extends fflib_SObjects2
        implements IContacts
{
    public Contacts(List<Contact> records)
    {
        super(records, Schema.Contact.SObjectType);
    }

    public class Constructor implements fflib_IDomainConstructor
    {
        public fflib_IDomain construct(List<Object> objectList)
        {
            return (fflib_IDomain) new Contacts((List<SObject>) objectList);
        }
    }
}
```

Add the missing methods which are defined by the interface.

> :sparkles: Use the Short-Key **CTRL + I**, then select 'Create interface method'

```apex
public IContacts setMailingCountryByAccountId(Map<Id, String> shippingCountryById)
{
}
```

Now we can write the logic for the methods.
The logic is quite simple we skip writing another To paragraph.

> :sparkles: Use Live-Template **iter** to create loop

> :sparkles: Use Live-Template **if** to create single condition statement

```apex
public IContacts setMailingCountryByAccountId(Map<Id, String> shippingCountryById)
{
    for (Contact record : (List<Contact>) getRecords())
    {
        if (shippingCountryById.containsKey(record.AccountId))
        {
            record.MailingCountry = shippingCountryById.get(record.AccountId);                
        }
    }
}
```

### Create Contacts selector implementation
The final failing issue is the missing implementation for Contacts Selector.
Create a new class named `ContactsSelector` based on the "Apex Class - Selector" template,
and implement it from `IContactsSelector`. 

<div>
<img src="images/new-file-contactsselectorImp.png" align="left" height="200" width="320" >
</div>

Add the missing methods which are defined by the interface.

> :sparkles: Use the Short-Key **CTRL + I**, then select 'Create interface method'


### Deploy implementations
Now everything should be deploying successfully to your Scratch Org.

## Add business logic trigger points
The feature test is currently still failing.
We have written our business logic but not defined a point
where it is being executed.

We have to take another look at our GIVEN, WHEN, THEN scenario.
The WHEN part will give guidance on when we need to execute our logic.

>    GIVEN an account with contact records<br/>
>    **WHEN the ShippingCountry is changing on the account record**<br/>
>    THEN the country should be copied to the MailingCountry field on all the child contacts of that account
 
In our story we want to listen to a change on the Account record.
For the purpose of this training we choose to use a standard Trigger,
however a Change Event trigger would have probably made more sense.


### Create Trigger
Let's create a new Trigger for the Accounts object.

<div>
<img src="images/new-file-accounttrigger.png" align="left" height="240" width="340" >
</div>

```apex
trigger AccountTrigger on Account 
        (before insert, before update, before delete, after insert, after update, after delete, after undelete)
{
}
```

Now we need to call the trigger handler from the Apex Enterprise Patterns framework.
The trigger handler is part of the implementation `fflib_SObjectDomain`. 
it should __not__ be considered part of a Domain.
```apex
trigger AccountTrigger on Account 
        (before insert, before update, before delete, after insert, after update, after delete, after undelete)
{
    fflib_SObjectDomain.triggerHandler(AccountTriggerHandler.class);
}
```

### Trigger the business logic
Now we need to create a trigger handler and instruct it to execute the business logic.
The trigger handler is part of the class `fflib_SObjectDomain`,
therefore we extend our new class from there.

```apex
public interface IAccountTriggerHandler extends fflib_ISObjectTriggerHandler { }
```

```apex
public class AccountTriggerHandler
        extends fflib_SObjectTriggerHandler
        implements IAccountTriggerHandler
{
    public AccountTriggerHandlerImp(List<Account> records)
    {
        super(records, Schema.Account.SObjectType);
    }
    
    public class Constructor implements fflib_SObjectDomain.IConstructable2
    {
        public fflib_SObjectDomain construct(List<SObject> sObjectList)
        {
            return new AccountTriggerHandlerImp(sObjectList);
        }

        public fflib_SObjectDomain construct(List<SObject> sObjectList, SObjectType sObjectType)
        {
            return new AccountTriggerHandlerImp(sObjectList);
        }
    }
}
```

It makes sense that out business logic will be executed on an "AfterUpdate" event.
We need to override the method `onAfterUpdate`.

> :sparkles: Use the Short-Key **CTRL + O**, then select 'onAfterUpdate'.

```apex
public override void onAfterUpdate(Map<Id, SObject> existingRecords)
{
}
```

In this method we call our logic, 
and start by pasting the WHEN and THEN part of our user story.
```apex
public override void onAfterUpdate(Map<Id, SObject> existingRecords)
{
  // WHEN the ShippingCountry is changing on the account record
  // THEN the country should be copied to the MailingCountry field on all the child contacts of that account
}
```
Then we translate that into a method call. 
It is better to create a long name than a short name that is not descriptive enough.
```apex
public override void onAfterUpdate(Map<Id, SObject> existingRecords)
{
    onChangedShippingCountryCopyCountryToContactMailingCountry();
}
```

Now create a private local method to trigger our business logic

> :sparkles: Use the Short-Key **ALT + ENTER**, then select 'Create method'.

```apex
private void onChangedShippingCountryCopyCountryToContactMailingCountry()
{
}
```

In this method we first need to look for changed records.
When there are records meeting that condition 
then we execute the business logic for those records.

> :sparkles: Use Live-Template **guard**, to create a guard clause.

```apex
private void onChangedShippingCountryCopyCountryToContactMailingCountry()
{
    List<SObject> changedRecords = getChangedRecords(Schema.Account.ShippingCountry);
    
    if (changedRecords.isEmpty()) return;
    
    ((IAccountsService) Application.Service.newInstance(IAccountsService.class))
        .copyShippingCountryToContacts(changedRecords);
}
```
We use a guard clause to prevent further execution when there are no records meeting the criteria.
Then we can call the high level business logic on the service layer
by calling the Application to return an instance of the service class.

It is quite annoying to see the long line for requesting a new instance of the service from the application.
It is also very likely that other methods might need to do the same call.
Therefore, it's best to extract this into its own lazy loading class attribute.

> :sparkles: Use the Short-Key **ALT + CMD + V**, to extract the call to application.

```apex
public class AccountTriggerHandler
        extends fflib_SObjectTriggerHandler
        implements IAccountTriggerHandler
{
    private IAccountsService Service =
            ((AIccountsService) Application.Service.newInstance(IAccountsService.class));
    ...

    private void onChangedShippingCountryCopyCountryToContactMailingCountry()
    {
        ....
     
        Service.copyShippingCountryToContacts(changedRecords);
    }
}
```
Now we need to resolve the missing reference and clean it up by extracting 
a constant for the AccountsService.

### Execute the feature test and resolve the issues
Keep on executing the feature test and resolve the issues.

> SObject row was retrieved via SOQL without querying the requested field: Contact.AccountId

Open the Contact selector and add the field in the method `getSObjectFieldList`


## Refactoring
When all tests run successfully, we have complete the business requirement of the user story.
**But, we are not done yet!**

We need to go over all the code that we created and review for;
- easy to understand for other developers (or even yourself in a year from now),
- any static code analysis like SonarQube,
- reducing heap-size e.g. lazy loading,
- review execution time and find slow points to improve, optimize SOQL queries etc.


### Refactor - Accounts.accountsService
```apex
    private IAccountsService Service =
            ((IAccountsService) Application.Service.newInstance(IAccountsService.class));
```
When we review the above code snippet, we want to change this into a lazy loading object, 
as we do not always require to access the service.

> :sparkles: Use Live-Template **prw**, to write `{get; set;}`

> :sparkles: Use Live-Template **lazy**,
>
> :sparkles: Use Live-Template **lazyprw**, to combine lazy design pattern with getter and setter.

```apex
    private IAccountsService Service
    {
        get
        {
            if (Service == null)
            {
                Service = 
                        ((IAccountsService) Application.Service.newInstance(IAccountsService.class));
            }
            return Service;
        }
        private set;
    }
```

# Concluding

1. Have properly written user stories with a GIVEN, WHEN, THEN formula.
1. While refining the user story (after the high level technical design), write a TO paragraph.
1. Start by writing/updating the feature (integration) test.
1. Writing the high level business logic
    1. Add it to the Service layer, 
    1. use the TO paragraph.
    1. Write unit-test, mock any external call outside the scope of the method.
    1. translate the TO paragraph into method calls
    1. create method signatures for new methods on the interfaces. 
    So, that we do not have to be bothered with low level logic implementations while writing high level logic.
    1. Optionally: update unit-test.
    1. Run unit-Test
1. Write lower level logic by creating the implementations for the method signatures
   Low level logic should is typically located on the Domain and Selector but can also be another service method.
   Write another TO paragraph is the logic is complex, then write a unit-test and the source code. 
   Similar to the process of high level logic.