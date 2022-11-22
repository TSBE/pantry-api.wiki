Diese Modelle stellen die grundlegenden Daten dar, die in der Konzeptphase erstellt wruden, die spätere implementierung kann abweichen.

Für die definitive implementierung der Modelle ist der Source Code im Repository.

### Account

```csharp
/// <summary>
/// Represents an account that holds user informations.
/// </summary>
public class Account 
{
    // Represents the database internal id.
    public int Id { get; set; }
    // The users first name.
    public string FirstName { get; set; }
    // The users last name.
    public string LastName { get; set; }
    // A guid which is the public invate id.
    public Guid FriendsCode { get; set; }
    // Some id from the auth provider.
    public string OAuhtId { get; set; }
}
```

### Device

```csharp
/// <summary>
/// Represents a users device.
/// </summary>
public class Device 
{
    // Represents the database internal id.
    public int Id { get; set; }
    // A device name.
    public string Name { get; set; }
    // The device model.
    public string Model { get; set; }
    // The device token for push notifications.
    public string DeviceToken { get; set; }
    // Information about the operating system.
    public Platform Platform { get; set; }
    // Installation identifier.
    public Guid InstallationId { get; set; }
}
```

### Household

```csharp
/// <summary>
/// Represents a household.
/// </summary>
public class Household 
{
    // Represents the database internal id.
    public int Id { get; set; }
    // The name of the household.
    public string Name { get; set; }
    // The account this household belongs to.
    public Account Owner { get; set; }
    // The Subscription type.
    public SubscriptionType SubscriptionType { get; set; }
}
```

### Article

```csharp
/// <summary>
/// Represents article.
/// </summary>
public class Article 
{
    // Represents the database internal id.
    public int Id { get; set; }
    // The name of the article.
    public string Name { get; set; }
    // The best before date.
    public DateTime BestBeforeDate { get; set; }
    // The quantity article.
    public int Quantity { get; set; }
    // The content of the article.
    public string Content { get; set; }
    // The content type of the article.
    public ContentType ContentType { get; set; }
}
```

### Storage location

```csharp
/// <summary>
/// Represents a storage location for articles.
/// </summary>
public class StorageLocation 
{
    // Represents the database internal id.
    public int Id { get; set; }
    // The name of the location.
    public string Name { get; set; }
    // The description.
    public string Description { get; set; }
}
```

### Invitation

```csharp
/// <summary>
/// Represents an Invitation to a household.
/// </summary>
public class Invitation 
{
    // Represents the database internal id.
    public int Id { get; set; }
    // A guid which is the public invate id.
    public Guid FriendsCode { get; set; }
    // The creator of the invitation.
    public Account Creator { get; set; }
    // Invitation valid until.
    public DateTime ValidUntilDate { get; set; }
    // The household to which this invitation belongs.
    public Household Household { get; set; }
}
```
