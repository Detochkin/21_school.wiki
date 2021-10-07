<h2>Basic functions:</h2>

1. isalpha
1. isdigit
1. isalnum
1. isascii
1. isprint
1. strlen
1. memset
1. bzero
1. memcpy
1. memmove
1. strlcpy
1. strlcat
1. toupper
1. tolower
1. strchr
1. strrchr
1. strncmp
1. memchr
1. memcmp
1. strnstr
1. atoi

### Using malloc:
22. calloc
23. strdup

## Part 2 - Additional functions
Function name: ft_substr
Prototype: char *ft_substr(char const *s, unsigned int start,
size_t len);
Turn in files -
Parameters:
#1. The string from which to create the substring.
#2. The start index of the substring in the string ’s’.
#3. The maximum length of the substring.

Return value The substring. NULL if the allocation fails.

External functs. malloc

Description Allocates (with malloc(3)) and returns a substring
from the string ’s’. The substring begins at index ’start’ and is of
maximum size ’len’.


