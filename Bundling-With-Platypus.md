If you've heard of FFI::Platypus you probably know that you can use it to easily write Perl bindings for existing system libraries:

```perl
use FFI::Platypus 1.00;
use FFI::CheckLib qw( find_lib_or_die );
my $ffi = FFI::Platypus->new( api => 1 );
# uses the system libarchive
$ffi->lib( find_lib_or_die( lib => 'archive' ) );
```

You may even know that Platypus integrates nicely with Alien for seamless instillation experience:

```perl
use FFI::Platypus 1.00;
use Alien::Libarchive3;
use FFI::CheckLib qw( find_lib_or_die );
my $ffi = FFI::Platypus->new( api => 1 );
$ffi->lib( Alien::Libarchive3->dynamic_libs );
```

What you might not realize is that you can also bundle your own compiled code with your Perl extension.  There are a couple of reasons that you might want to do this.  For one you might have a tight loop in your Perl application that would benefit from the speed that a compiled language would give you.  For another, you might need to write a little code to smooth over the edges of an FFI unfriendly library.  Whatever the case, all you need to do is throw some C code into a directory named `ffi`.  Lets' use this simple `person_t` class written in C.

```c
/* lives in ffi/person.c */

#include <stdlib.h>
#include <string.h>

typedef struct {
    char *name;
    int lucky_number;
} person_t;

person_t *
person_new(const char *class, char *name, int lucky_number) {
    person_t *self;
    self = malloc(sizeof(person_t));
    self->name = strdup(name);
    self->lucky_number = lucky_number;
    return self;
}

char *
person_name(person_t *self) {
    return self->name;
}

int
person_lucky_number(person_t *self) {
    return self->lucky_number;
}

void
person_DESTROY(person_t *self) {
    free(self->name);
    free(self);
}
```

Now we can write a Perl class based on this C code:

```perl
package Person;

use strict;
use warnings;
use 5.014;
use FFI::Platypus 1.00;

my $ffi = FFI::Platypus->new( api => 1 );

# use the bundled code as a library
$ffi->bundle;

# use the person_ prefix
$ffi->mangler(sub {
    my $symbol = shift;
    $symbol =~ s/^/person_/r;
});

# Create a custom type mapping for the person_t (C) and Person (perl)
# classes.
$ffi->type( 'object(Person)' => 'person_t' );

$ffi->attach( new          => [ 'string', 'string', 'int' ] => 'person_t' );
$ffi->attach( name         => [ 'person_t' ] => 'string' );
$ffi->attach( lucky_number => [ 'person_t' ] => 'int' );
$ffi->attach( DESTROY      => [ 'person_t' ] );

1;
```

A few things here are worth noticing.  First of all we use the `bundle` method to find the C code that goes with this class.

```perl
$ffi->bundle
```

While we are developing this class it will:

 1. Find the code in the `ffi` directory,
 2. Compile it using the C compiler
 3. Link into a dynamic library
 4. Configure Platypus to use that dynamic library.

Later on, I will show how we can use `ExtUtils::MakeMaker` to build this code at install time just once and use it at runtime, so it will:

 1. Find the dynamlic library already installed in the appropriate location
 2. Configure Platypus to use that

Next we use the `mangler` method to tell Platypus that all the functions that we are interested in start with the `person_` prefix

```perl
# use the person_ prefix
$ffi->mangler(sub {
    my $symbol = shift;
    $symbol =~ s/^/person_/r;
});
```