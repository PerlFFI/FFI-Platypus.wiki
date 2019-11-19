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