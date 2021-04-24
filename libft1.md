	# Libft

Sorting by header type
>ex: `type.h`

## String

| Name	| Description	| 
| ----	| -----------	| 
| [bzero][ft_bzero]		| Erases the data in the **n** bytes of the memory, by write zeros('\0') to that area. |
| [memset][ft_memset]	| Fills the data in the **n** bytes of the memory, by write **c** type to that area. |
| [memcpy][ft_memcpy]	| Copies **n** bytes of the memory from source to dest |
| [memccpy][ft_memccpy]	| Copies **n** bytes of the memory from source to dest, stops if the **c** type is found |
| [memmove][ft_memmove]	| Copies **n** bytes of the memory from source to dest, the copy is done in reverse order to avoid overlapping |
| [memcmp][ft_memcmp]	| Compares **n** bytes of the memory areas in **s1** and **s2** |
| [memchr][ft_memchr]	| Scans **n** bytes of the memory for the first instance of **c** type. Returns a pointer to the matching byte or NULL if **c** is not found. |
| [memdel][ft_memdel]	| Free the given memory and then puts the pointer to NULL |
| ---- --- -- -| |
| [strcpy][ft_strcpy]	| Copies the string from source to dest |
| [strcat][ft_strcat]	| Appends the string source to the dest string |
| [strncpy][ft_strncpy]	| Copies **n** bytes of the string from source to dest |
| [strncat][ft_strncat]	| Appends **n** bytes of the source string to the dest string |
| [strlcpy][ft_strlcpy]	| Copies **size -1**(reserved to NULL). Return the total length of the string thats tried to create(source). |
| [strlcat][ft_strlcat]	| Appends the string source to the dest string where **size -1** is the total size of string created. Returns the total length of the string thats was tried created, dest length + source length or size + source length if size is fewer than dest length. |
| [strcmp][ft_strcmp]	| Compares the two given strings **s1** and **s2**. |
| [strncmp][ft_strncmp]	| Compares **n** bytes of the string areas in **s1** and **s2**. |
| ---- --- -- -| |
| [strlen][ft_strlen]	| Returns the length of the string |
| [strnlen][ft_strnlen]	| Returns the length of the string until **n** or NULL type is found |
| [strclen][ft_strclen]	| Returns the length of the string until first instance of **c** type or NULL type. |
| [strslen][ft_strslen]	| Returns the length of the string until first instance of the **substr** string. |
| ---- --- -- -| |
| [strchr][ft_strchr]	| Scans the string for the first instance of the **c** type. Returns a pointer to the matching byte or NULL if **c** is not found. |
| [strrchr][ft_strrchr]	| Scans the string for the first instance of the **c** type from the last byte('\0') to the first. Returns a pointer to the matching byte or NULL if the byte is not found. |
| [strstr][ft_strstr]	| Scans the string for the first instance of the **substr** string. Returns a pointer to the first character of the matching strings. |
| [strnstr][ft_strnstr]	| Scans **n** bytes of the string for the first instance of the **substr** string. Returns a pointer to the frist character of the matching strings. |
| ---- --- -- -| |
| [calloc][ft_calloc]	| Allocates **size** bytes and sets the allocate memory with zeros('\0'). Returns a pointer to the first byte of the allocated memory |
| [strdup][ft_strdup]	| Allocates and copies the given string to the allocated string. Returns a pointer to the new string. |
| [substr][ft_substr]	| Allocates and copies a substring terminated in NULL of the given string from **start** until **len** |
| [strjoin][ft_strjoin]	| Allocates **s1** len + **s2** len and copies the **s1 to the allocated string and then appends **s2** to it. Returns a pointer to the start of the new string. |
| [strtrim][ft_strtrim]	| Allocates and copies the given string without the **set** in the start and the end of the new string. |
| [split][ft_split]		| Allocates a array of strings all terminated by '\0' including the array itself (NULL)obtained by spliting **s** using the character **c** as a delimiter. |
| [strmapi][ft_strmapi]	| Applies the function ’f’ to each character of the string ’s’ to create a new string resulting from successive applications of ’f’. |


[ft_bzero]: ../string/# "ft_bzero"
[ft_memset]: ../string/ft_memset.c "ft_memset"
[ft_memcpy]: ../string/ft_memcpy.c "ft_memcpy"
[ft_memccpy]: ../string/ft_memccpy.c "ft_memccpy"
[ft_memmove]: ../string/ft_memmove.c "ft_memmove"
[ft_memcmp]: ../string/ft_memcmp.c "ft_memcmp"
[ft_memchr]: ../string/ft_memchr.c "ft_memchr"
[ft_memdel]: ../string/ft_memdel.c "ft_memdel"


[ft_strcpy]: # "42everywhere"
[ft_strcat]: # "42everywhere"
[ft_strlcpy]: # "42everywhere"
[ft_strlcat]: # "42everywhere"
[ft_strncpy]: # "42everywhere"
[ft_strncat]: # "42everywhere"
[ft_strcmp]: # "42everywhere"
[ft_strncmp]: # "42everywhere"

[ft_strlen]: # "42everywhere"
[ft_strnlen]: # "42everywhere"
[ft_strclen]: # "42everywhere"
[ft_strslen]: # "42everywhere"

[ft_strchr]: # "42everywhere"
[ft_strrchr]: # "42everywhere"
[ft_strstr]: # "42everywhere"
[ft_strnstr]: # "42everywhere"

[ft_calloc]: # "42everywhere"
[ft_strdup]: # "42everywhere"
[ft_substr]: # "42everywhere"
[ft_strjoin]: # "42everywhere"
[ft_strtrim]: # "42everywhere"
[ft_split]: # "42everywhere"
[ft_strmapi]: # "42everywhere"

## Put

| Name	| Description	|
| ----	| -----------	|
| [putchar][ft_putchar]	| Output a character on the screen |
| [putstr][ft_putstr]	| Output a string on the screen |
| [putnstr][ft_putnstr]	| Output a string on the screen until **n** characters is printed|
| [putcstr][ft_putcstr]	| Output a string on the screen until **c** is find it|
| [putsstr][ft_putsstr]	| Output a string on the screen until a substring **s** is find it|
| [putnbr][ft_putnbr]	| Output a integer value on the screen |
| ---- --- -- -| |
| [putchar_fd][ft_putchar_fd]	| Output a character on a given filedescriptor **fd**|
| [putstr_fd][ft_putstr_fd]	| Output a string on a given filedescriptor **fd**|
| [putendl_fd][ft_putendl_fd]	| Output a string with a linebreak in the end on a given filedescriptor **fd**|
| [putnbr_fd][ft_putstr_fd]	| Output a integer value on a given filedescriptor **fd**|

[ft_putchar]: # "put"
[ft_putstr]: # "put"
[ft_putnstr]: # "put"
[ft_putcstr]: # "put"
[ft_putsstr]: # "put"
[ft_putnbr]: # "put"

[ft_putchar_fd]: # "put"
[ft_putstr_fd]: # "put"
[ft_putendl_fd]: # "put"
[ft_putnbr_fd]: # "put"

## Ctype

| Name	| Description		|
| ----	| -----------		|
| [islower][ft_islower]		| Check if character is lowercase letter |
| [isupper][ft_isupper]		| Check if character is uppercase letter |
| [isalpha][ft_isalpha]		| Check if character is an alphabet letter |
| [isdigit][ft_isdigit]		| Check if character is decimal digit letter |
| [isalnum][ft_isalnum]		| Check if character is an alphabet letter or decimal digit letter |
| [isascii][ft_isascii]		| Check if character is an ascii(0 - 127) letter |
| [isxdigit][ft_isxdigit]	| Check if character is a hexadecimal digit letter |
| [isspace][ft_isspace]		| Check if character is a white-space letter |
| [isprint][ft_isprint]		| Check if character is a pritable letter |
| [tolower][ft_tolower]		| Convert the character from uppercase to lowercase |
| [toupper][ft_toupper]		| Convert the character from lowercase to uppercase |

[ft_islower]: # "onetwo"
[ft_isupper]: # "onetwo"
[ft_isalpha]: # "onetwo"
[ft_isdigit]: # "onetwo"
[ft_isalnum]: # "onetwo"
[ft_isascii]: # "onetwo"
[ft_isxdigit]: # "onetwo"
[ft_isspace]: # "onetwo"
[ft_isprint]: # "onetwo"
[ft_tolower]: # "onetwo"
[ft_toupper]: # "onetwo"

## Conv

| Name	| Description		|
| ----	| -----------		|
| [atoi][ft_atoi]		| Converts a string with digits to a integer. |
| [itoa][ft_itoa]		| Returns a allocated string converted from a integer. |
| [utoa][ft_utoa]		| Returns a allocated string converted from a unsgined integer. |
| [xtoa][ft_xtoa]		| Returns a allocated string converted from a hexadecimal. |
| [iwtoa][ft_iwtoa]		| Returns a allocated string with minimum size converted from a integer. |
| [tochar][ft_tochar]	| Converts the ones of a integer into a char. |
| [utochar][ft_utochar]	| Converts the ones of a unsigned integer into a char. |
| [xtochar][ft_xtochar]	| Converts the ones of a hexadecimal into a char. |
| [nbrcpy][ft_nbrcpy]	| Converts a integer to a string from source to dest. |
| [unbrcpy][ft_unbrcpy]	| Converts a unsigned integer to a string from source to dest. |
| [xnbrcpy][ft_xnbrcpy]	| Converts a hexadecimal to a string from source to dest. |

[ft_atoi]: # "toi"
[ft_itoa]: # "toi"
[ft_utoa]: # "toi"
[ft_xtoa]: # "toi"
[ft_iwtoa]: # "toi"
[ft_tochar]: # "toi"
[ft_utochar]: # "toi"
[ft_xtochar]: # "toi"
[ft_nbrcpy]: # "toi"
[ft_unbrcpy]: # "toi"
[ft_xnbrcpy]: # "toi"

## Lst

| Name	| Description		|
| ----	| -----------		|
| [lstnew][ft_lstnew]				| Allocates and returns a new element. The variable 'content' is initialized with the value of the parameter 'content'. The variable 'next' ins initialized to NULL. |
| [lstadd_front][ft_lstadd_front]	| Adds the element 'new' at the beginning of the list. |
| [lstadd_back][ft_lstadd_back]		| Adds the element 'new' at the end of the list. |
| [lstclear][ft_lstclear]			| Deletes and free the given element and every sucessor of that element, using the function 'del' and free. |
| [lstdelone][ft_lstdelone]			| Takes as a parameter an element and frees the memory of the element's content using the function 'del' given as a parameter and free the element. |
| [lstiter][ft_lstiter]				| Iterates the list 'lst' and applies the function 'f' to the content of each element. |
| [lstlast][ft_lstlast]				| Returns the last element of the list. |
| [lstmap][ft_lstmap]				| Iterates the list 'lst' and applies the function 'f' to the content of each element. Creates a new list resulting of the successive applications of the function 'f'. The 'del' function is used to delete the content of an element if needed. |
| [lstsize][ft_lstsize]				| Counts the number of elements in a list. |

[ft_lstadd_back]: # "lst"
[ft_lstadd_front]: # "lst"
[ft_lstclear]: # "lst"
[ft_lstdelone]: # "lst"
[ft_lstiter]: # "lst"
[ft_lstlast]: # "lst"
[ft_lstmap]: # "lst"
[ft_lstnew]: # "lst"
[ft_lstsize]: # "lst"

## Math

| Name	| Description		|
| ----	| -----------		|
| [abs][ft_abs]				| Returns a module of the given number |
| [nbrlen][ft_nbrlen]		| Returns a number of digits of a integer number|
| [unbrlen][ft_unbrlen]		| Returns a number of digits of a unsigned integer number |
| [xnbrlen][ft_xnbrlen]		| Returns a number of digits of a hexadecimal number |

[ft_abs]: # "math"
[ft_nbrlen]: # "math"
[ft_unbrlen]: # "math"
[ft_xnbrlen]: # "math"
