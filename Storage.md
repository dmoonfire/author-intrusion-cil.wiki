The storage system manages the persistence of projects and their associated data. It is abstracted to handle the differences between various types of storage, such as a local file system or a cloud provider. It also handles working with Git repositories or Zip archived files.

# `IStorage`

The core of the storage system is the `IStorage` which represents a single project. In the file system, this would be a single directory (including its subdirectories). A [project](Project) will have exactly one `IStorage` provider.

Possible implementations, some of which may not work:

* `DirectoryStorage`  
	Represents a single directory in the file system.
* `GitStorage`  
	A storage that represents a single directory in the file system but aware of Git operations such as commit and renaming.
* `ZipStorage`  
	A storage that uses a single Zip archive as the contents of the entire project. This would have the extension of `.aipz`.
* `DropboxStorage`
	A storage that goes directly to the Dropbox API (as opposed to a file system that is managed by Dropbox).
	
# `IStorageProvider`

The `IStorageProvider` represents a source of `IStorage` objects in a manner than can be displayed to the user. This can represent a website (such as GitLab or authorintrusion.com), the local file system, or another collection. There isn't a one-to-one mapping with `IStorage` objects since the file system would potentially return `DirectoryStorage`, `GitStorage`, or `ZipStorage` as appropriate.

A storage provider is *instanced* to allow for multiple accounts for a given provider (for example two different logins or two different GitLab instances). This mean that each storage provider also has a unique ID (Guid) to represent it internally. This ID is used for handling recently opened lists.

Possible methods and properties:

* Guid StorageProviderId { get; }
* StorageProviderFactoryParameters Parameters { get; }
* IStorageContainer GetDefaultContainer()
* IStorage GetStorage(string storageId)

Possible implementations and ideas:

* `FileSystemStorageProvider`
* `GitLabStorageProvider`
* `AuthorIntrusionStorageProvider`

# `IStorageContainer`

When opening a project, we need to have some form of navigation into a `IStorageProvider` that allows for selecting an existing project or figuring out where to create a new one. This will be implemented like a directory structure that the user will navigation through on-screen.

For providers like `FileSystemStorageProvider`, it will scan the directory for possible storage objects, including scanning into Zip archives or identifying Git repositories inside directories.

Possible methods and properties:

* IStorageContainer Parent  
	Will be null the container is in the root project.
* IEnumerable<IStorageMetadata> GetStorages()
* IEnumerable<IStorageContainer> GetContainers()

# `IStorageMetadata`

This is used to query and display information about a project without reading the contents. This is implemented as a separate interface because the cloud providers may retrieve the information in a more efficient manner.

Possible properties:

* string Creator { get; }
* string Title { get; }
* string StorageId { get; }
* IStorage GetStorage()  
	This is used to actually open the project.
	
# `IStorageProviderFactory`

A provider factory creates a type of provider, such as `GitLabStorageProvider`, and can be used to create that type of provider with some additional information.

Possible methods and properties:

* string StorageProviderFactoryId { get; }
* IStorageProvider CreateProvider(StorageProviderFactoryParameters parameters)

# `StorageProviderFactoryParameters`

Extends `Dictionary<string, object>` (which must be serializable via YAML) to provide information about a storage provider.

* Guid StorageProviderId { get; }
* string StorageProviderFactoryId { get; }

The one key that will be in there is "StorageProviderId" as a Guid.

# `StorageProviderManager`

Encapsulates the management of `IStorageProvider` objects. This works with the various `IStorageProviderFactory` instances and other objects to reconstruct known providers from settings. It is also used to retrieve the known providers.

This will also handle the recently opened list.

Possible methods and properties:

* IStorageProvider GetStorageProvider(StorageProviderParameters parameters)  
