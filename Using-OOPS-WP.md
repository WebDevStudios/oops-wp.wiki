# What is OOPS-WP?
OOPS-WP is a lightly-opinionated collection of abstract classes, traits,
and interfaces designed to promote object-oriented design thinking in
WordPress development. Its primary goal is to give engineers the tools
they need to quickly and consistently scaffold common WordPress data
structures, such as custom post types, taxonomies, settings pages,
REST API routes, Gutenberg blocks, widgets, shortcodes, and more, by
using a composition and SOLID-based approach to plugin and theme
architecture.

## What is SOLID, and how does OOPS-WP follow it?
SOLID comprises the first 5 principles of object-oriented design:

1. Single responsibility principle
2. Open-closed principle
3. Liskov substitution principle
4. Interface segregation principle
5. Dependency Inversion principle

[You can read a really great article about SOLID at scotch.io](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design).
OOPS-WP promotes object-oriented programming and SOLID principles by
defining a structure for how common structural elements should be
initialized in WordPress plugins and themes. Specifically, OOPS-WP:

- Promotes single-responsibility by making objects focus on a particular
task: registering a post type, setting up the objects needed for a feature,
registering an API route, etc.
- Provides a set of objects which can be easily extended but not modified.
- Allows changing of objects so long as they abide by the same contracts,
meaning we can replace code more easily down the line.
- Separates interfaces by defining contracts for particular structures (less
so in 0.1.0, but moreso in future releases)
- Leads to dependency inversion by promoting composition over inheritance.

# OOPS-WP Structures and Utilities
## Structures introduced in 0.2.0
### [Plugin](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Plugin/Plugin.php)
A _Plugin_ object is one that represents the primary class of a WordPress plugin.

In future releases, the _Plugin_ abstract may be updated to include additional functionality that is specific
to plugin registration, such as methods for retrieving methods from the plugin bootstrap file, default activation or
deactivation routines, etc. In version 0.2.0, the _Plugin_ abstract class was introduced primarily for lexical reasons.
It extends the _ServiceRegistrar_ class, because the primary responsibility of the main plugin class is to instantiate the
various services which the plugin itself provides.

### [Taxonomy](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Content/Taxonomy.php)
The _Taxonomy_ class is an object that can be extended to quickly register a new
custom taxonomy. It provides an extremely limited set of default arguments necessary to hook
the taxonomy into WordPress (that is, the labels that you are required to define), and
will throw exceptions if any values are missing, such as the taxonomy slug or object types
to which it's associated (e.g., post, attachment).

### [ContentType](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Content/ContentType.php)
The _ContentType_ class was introduced to define an abstract structure for objects that
are responsible for registering content with WordPress in a unified way. Specifically,
the _PostType_ and _Taxonomy_ classes each extend this class, because both post types
and taxonomies require that you define a slug, an array of arguments, and an array
of labels to register them with WordPress.

It is possible that there may be other uses for this class in the future, both within
OOPS-WP or within your own projects which use it. Any object that requires a slug,
an array of arguments and an array of labels would be a candidate to extend this class.

### [Shortcode](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Content/Shortcode.php)
The _Shortcode_ class was introduced to facilitate registration of custom shortcodes
within WordPress. Objects extending this class must define both a `register` and `render`
method, the latter of which is required because all shortcodes must output something
to the display. The _Shortcode_ class implements the _ShortcodeInterface_ interface.

## Utilities introduced in 0.2.0
### [Renderable](https://github.com/WebDevStudios/oops-wp/blob/master/src/Utility/Renderable.php)
The _Renderable_ interface was introduced to allow implementing classes to uniformly
declare how their data is output to a display. It requires a single method, `render`.
The body of this method in implementing classes should contain logic which echoes
or prints data to the screen, either via the use of a PHP `echo` statement, or
by requiring templates which are subsequently output.

In the 0.2.0 release, the _Shortcode_ class is one such structure which implements
_Renderable_.

### Structure interfaces
Some structure-specific interfaces were introduced in 0.2.0 to allow for some additional flexibility for engineers
when scaffolding projects. These include:
* [PluginInterface](https://github.com/WebDevStudios/oops-wp/blob/0.2.0/src/Structure/Plugin/PluginInterface.php)
* [ContentTypeInterface](https://github.com/WebDevStudios/oops-wp/blob/0.2.0/src/Structure/Content/ContentTypeInterface.php)
* [ShortcodeInterface](https://github.com/WebDevStudios/oops-wp/blob/0.2.0/src/Structure/Content/ShortcodeInterface.php)
* [EditorBlockInterface](https://github.com/WebDevStudios/oops-wp/blob/0.2.0/src/Structure/Editor/EditorBlockInterface.php)

The aforementioned S.O.L.I.D. principles dictate that we must rely on abstractions, not concretions, and that
it's advisable to write code against an interface. Some of these interfaces may seem redundant, particularly in
cases where they're nearly interchangeable with the abstract classes which implement them, such as _Plugin_. The rationale
for this decision, however, is that a primary goal of this library is to allow engineers who use it decide what approach
they want to take. It is certainly possible that one may want their concrete classes to implement the interfaces that
OOPS-WP provides without necessarily extending the abstracts. Making these interfaces available provides them that
flexibility.

## Structures introduced in 0.1.0
Structures are abstract classes that can be extended during plugin and
theme development, the result of which will become some kind of "thing"
in WordPress - a post type, a shortcode, a widget, etc.

#### [Service](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Service.php)
A _Service_ in OOPS-WP represents a functional component in WordPress.

For instance, as a developer who is building a custom plugin for a client,
you might be tasked with extending WordPress to provide some additional
post types and taxonomies. You could create a ContentRegistrationService
object that contains references to each individual post type and taxonomy,
each of which would be represented by their own class file. The job of the
service is to create each of those objects and to fire its hooks at
runtime.

#### [ServiceRegistrar](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/ServiceRegistrar.php)
A _ServiceRegistrar_ is an object that registers a collection of Services.

Continuing with the ContentRegistrationService example above,
let's say that your client's plugin also required some custom REST API
routes, some WP-CLI commands, and a few custom settings pages.

Instead of putting all of the logic for those different pieces of functionality
into a single class or functions file, you could split the responsibility
of each feature set into its own Service class: an ApiService,
a CliService, and a SettingsService. The role of the _ServiceRegistrar_
is to contain references to those individual services, creating their
objects and triggering their WordPress hooks at runtime.

#### [PostType](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Content/PostType.php)
The _PostType_ class is an object that can be extended to quickly register
a new custom post type. It provides a small set of arguments needed
to hook the post type with WordPress, and requires that you define a
slug and an array of labels that WordPress will need to load it.

#### [EditorBlock](https://github.com/WebDevStudios/oops-wp/blob/master/src/Structure/Editor/EditorBlock.php)
The _EditorBlock_ class can be used when registering a new Gutenberg
block with WordPress. It defines a set of abstract methods that your
child class will define in order to give your blocks a type and paths
to its assets.

### Utilities introduced in 0.1.0
Utilities are interfaces and traits that your own classes can implement
and use, ensuring that your objects define the methods that are needed
at runtime. Generally, these interfaces are small, and importantly, they
promote the L in SOLID - letting you switch out one kind of object for
another in the future, so long as that new object still abides by the
same interface.

#### [Hookable](https://github.com/WebDevStudios/oops-wp/blob/master/src/Utility/Hookable.php)
The _Hookable_ interface requires a single method, `register_hooks`, which
should be implemented by objects that need to hook into WordPress.
The `register_hooks` method helps keep all of those hooks in one place
within a class file.

#### [Registerable](https://github.com/WebDevStudios/oops-wp/blob/master/src/Utility/Registerable.php)
The _Registerable_ interface can be used by classes that require some kind
of "registration" with WordPress. Generally, these are objects that
subsequently call some type of WordPress registration function, such as
`register_post_type`, `register_taxonomy`, `add_shortcode`, etc.

#### [Runnable](https://github.com/WebDevStudios/oops-wp/blob/master/src/Utility/Runnable.php)
The _Runnable_ interface requires a single method, `run`, which can be
implemented by objects that need to trigger some kind of process after
instantiation. This might be something like a plugin or _Service_ object,
which first gets initialized, then subsequently needs to be run.

The `run` method helps support unit testing by classes that implement
it, because boot-up logic that requires interaction with the WordPress
APIs can be stored in here, allowing us to create new objects without
tons of additional setup when writing tests.

#### [FilePathDependent](https://github.com/WebDevStudios/oops-wp/blob/master/src/Utility/FilePathDependent.php)
The _FilePathDependent_ trait can be used by objects that require some
kind of reference to a file path. One such example is the _EditorBlock_
class, which leverage this trait to indicate where the class is relative
to its JavaScript and CSS assets.

#### [AssetsLocator](https://github.com/WebDevStudios/oops-wp/blob/master/src/Utility/AssetsLocator.php)
The _AssetsLocator_ interface can be implemented by objects that require
some kind of URL reference to a file path. It differs from the
FilePathDependent trait because the location of assets required by
an object may not be within the file server and thus, is required
by an object to define its method body.

