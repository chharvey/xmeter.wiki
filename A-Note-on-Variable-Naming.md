The following convention of naming Less variables is used:

1. Global variables—accessible throughout the entire site's stylesheets—are prefixed with `@g-`.
2. Local variables—accessible within a page's or subsite's stylesheets—are prefixed with `@l-`. No such variables are in this package but the naming convention exists for your own packages.
3. Private variables—visible only within a partial Less file—are prefixed with `@p-`.
4. Scoped variables, including parameters, within blocks and mixins are not prefixed.
