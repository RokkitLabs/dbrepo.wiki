# DbRepo Attributes
DbRepo comes with some custom attributes, these can be added in places such as DB models to allow more fine tuned control, such as custom column names just for DbRepo and more. The documentation below will outline these and their features.

## RepoColumnName
`[RepoColumnName]` is an attribute that allows you to set the custom name of a database model, this allows you to interact differently with the database, for example using different naming conventions such as camel case, pascal case, where the rest of your code does not follow this. `[RepoColumnName]` takes one parameter, a string value which is the alias for the property. Basic usage is shown below.
```cs
using DbRepo.Attributes;
...
public class User
{
	[RepoColumnName("id")]
	[Column("id")]
	public int Id { get; set; }

	[Column("name")]
	public string Name { get; set; }
}
```
typically you would have to index this with `userObject.Id`, however with the use of `[RepoColumnName]` you can index it with either `userObject.Id` or `userObject.id` allowing for more flexibility within the program, such as receiving direct inputs through APIs.