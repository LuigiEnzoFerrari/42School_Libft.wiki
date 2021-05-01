# 42 Libft (pdf)

## Part 1 - Libc functions

| Name	| Description	| Name	| Description	| 
| ----	| -----------	| ----	| -----------	| 
| [memset][ft_memset] | Fills the data in the **n** bytes of the memory, by write **c** type to that area. | [strrchr][ft_strrchr]| Scans the string for the first instance of the **c** type from the last byte('\0') to the first. Returns a pointer to the matching byte or NULL if the byte is not found. |
| [bzero][ft_bzero] | Erases the data in the **n** bytes of the memory, by write zeros('\0') to that area. | [strnstr][ft_strnstr]| Scans **n** bytes of the string for the first instance of the **substr** string. Returns a pointer to the frist character of the matching strings. |
| [memcpy][ft_memcpy] | Copies **n** bytes of the memory from source to dest. | [strncmp][ft_strncmp]| Compares **n** bytes of the string areas in **s1** and **s2**. |
| [memccpy][ft_memccpy] | Copies **n** bytes of the memory from source to dest, stops if the **c** type is found | [atoi][ft_atoi]| Converts a string with digits to a integer. |
| [memmove][ft_memmove] | Copies **n** bytes of the memory from source to dest, the copy is done in reverse order to avoid overlapping. | [isalpha][ft_isalpha]| Check if character is an alphabet letter. |
| [memchr][ft_memchr] | cans **n** bytes of the memory for the first instance of **c** type. Returns a pointer to the matching byte or NULL if **c** is not found. | [isdigit][ft_isdigit]| Check if character is decimal digit letter. |
| [memcmp][ft_memcmp] | Compares **n** bytes of the memory areas in **s1** and **s2**. | [isalnum][ft_isalnum]| Check if character is an alphabet letter or decimal digit letter. |
| [strlen][ft_strlen] | Returns the length of the string. | [isascii][ft_isascii]| Check if character is an ascii(0 - 127) letter. |
| [strlcpy][ft_strlcpy] | Copies **size -1**(reserved to NULL). Return the total length of the string thats tried to create(source). | [isprint][ft_isprint]| Check if character is a pritable letter. |
| [strlcat][ft_strlcat] | Appends the string source to the dest string where **size -1** is the total size of string created. Returns the total length of the string thats was tried created, dest length + source length or size + source length if size is fewer than dest length. | [toupper][ft_toupper]| Convert the character from lowercase to uppercase. |
| [strchr][ft_strchr] | Scans the string for the first instance of the **c** type. Returns a pointer to the matching byte or NULL if **c** is not found. | [tolower][ft_tolower]| Convert the character from uppercase to lowercase. |

[ft_memset]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_memset.c "ft_memset"
[ft_bzero]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_bzero.c "bzero"
[ft_memcpy]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_memcpy.c "ft_memcpy"
[ft_memccpy]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_memccpy.c "ft_memccpy"
[ft_memmove]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_memmove.c "ft_memmove"
[ft_memchr]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_memchr.c "ft_memchr"
[ft_memcmp]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_memcmp.c "ft_memcmp"
[ft_strlen]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strlen.c "ft_strlen"
[ft_strlcpy]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strlcpy.c "ft_strlcpy"
[ft_strlcat]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strlcat.c "ft_strlcat"
[ft_strchr]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strchr.c "ft_strchr"
[ft_strrchr]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strrchr.c "ft_strrchr"
[ft_strnstr]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strnstr.c "ft_strnstr"
[ft_strncmp]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strncmp.c "ft_strncmp"
[ft_atoi]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/conv/ft_atoi.c "ft_atoi"
[ft_isalpha]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_isalpha.c "ft_isalpha"
[ft_isdigit]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_isdigit.c "ft_isdigit"
[ft_isalnum]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_isalnum.c "ft_isalnum"
[ft_isascii]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_isascii.c "ft_isascii"
[ft_isprint]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_isprint.c "ft_isprint"
[ft_toupper]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_toupper.c "ft_toupper"
[ft_tolower]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/ctype/ft_tolower.c "ft_tolower"

#### Using malloc

| Name	| Description	| 
| ----	| -----------	| 
| [calloc][ft_calloc]	| Allocates **size** bytes and sets the allocate memory with zeros('\0'). Returns a pointer to the first byte of the allocated memory. |
| [strdup][ft_strdup]	| Allocates and copies the given string to the allocated string. Returns a pointer to the new string. |

[ft_calloc]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_calloc.c "ft_calloc"
[ft_strdup]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strdup.c "ft_strdup"

## Part 2 - Additional functions


| Name	| Description	| 
| ----	| -----------	| 
| [ft_substr][ft_substr]			| Allocates and copies a substring terminated in NULL of the given string from **start** until **len**. |
| [ft_strjoin][ft_strjoin]			| Allocates **s1** len + **s2** len and copies the **s1** to the allocated string and then appends **s2** to it. Returns a pointer to the start of the new string. |
| [ft_strtrim][ft_strtrim]			| Allocates and copies the given string without the **set** in the start and the end of the new string. |
| [ft_split][ft_split]				| Allocates a array of strings all terminated by '\0' including the array itself (NULL)obtained by spliting **s** using the character **c** as a delimiter. |
| [ft_itoa][ft_itoa]				| Returns a allocated string converted from a integer. |
| [ft_strmapi][ft_strmapi]			| Applies the function ’f’ to each character of the string ’s’ to create a new string resulting from successive applications of ’f’. |
| [ft_putchar_fd][ft_putchar_fd]	| Output a character on a given filedescriptor **fd**. |
| [ft_putstr_fd][ft_putstr_fd]		| Output a string on a given filedescriptor **fd**. |
| [ft_putendl_fd][ft_putendl_fd]	| Output a string with a linebreak in the end on a given filedescriptor **fd**. | |
| [ft_putnbr_fd][ft_putnbr_fd]		| Output a integer value on a given filedescriptor **fd**. |

[ft_substr]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_substr.c "ft_substr"
[ft_strjoin]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strjoin.c "ft_strjoin"
[ft_strtrim]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strtrim.c "ft_strtrim"
[ft_split]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_split.c "ft_split"
[ft_itoa]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_itoa.c "ft_itoa"
[ft_strmapi]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/string/ft_strmapi.c "ft_strmapi"
[ft_putchar_fd]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/put/ft_putchar_fd.c "ft_putchar"
[ft_putstr_fd]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/put/ft_putstr_fd.c "ft_putstr_fd"
[ft_putendl_fd]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/put/ft_putendl_fd.c "ft_putendl"
[ft_putnbr_fd]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/put/ft_putnbr_fd.c "ft_putnbr_fd"

## Part 2 - Bonus part

| Name	| Description	| 
| ----	| -----------	| 
| [ft_lstnew][ft_lstnew]				| Allocates and returns a new element. The variable 'content' is initialized with the value of the parameter 'content'. The variable 'next' ins initialized to NULL. |
| [ft_lstadd_front][ft_lstadd_front]	| Adds the element 'new' at the beginning of the list. |
| [ft_lstsize][ft_lstsize]				| Counts the number of elements in a list. |
| [ft_lstlast][ft_lstlast]				| Returns the last element of the list. |
| [ft_lstadd_back][ft_lstadd_back]		| Adds the element 'new' at the end of the list. |
| [ft_lstdelone][ft_lstdelone]			| Takes as a parameter an element and frees the memory of the element's content using the function 'del' given as a parameter and free the element. |
| [ft_lstclear][ft_lstclear]			| Deletes and free the given element and every sucessor of that element, using the function 'del' and free. |
| [ft_lstiter][ft_lstiter]				| Iterates the list 'lst' and applies the function 'f' to the content of each element. |
| [ft_lstmap][ft_lstmap]				| Iterates the list 'lst' and applies the function 'f' to the content of each element. Creates a new list resulting of the successive applications of the function 'f'. The 'del' function is used to delete the content of an element if needed. |

[ft_lstnew]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstnew.c "lstnew"
[ft_lstadd_front]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstadd.c "lstadd"
[ft_lstsize]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstsize.c "lstsize"
[ft_lstlast]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstlast.c "lstlast"
[ft_lstadd_back]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstnew.c "lstadd_back"
[ft_lstdelone]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstnew.c "lstdelone"
[ft_lstclear]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstnew.c "lstclear"
[ft_lstiter]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstnew.c "lstiter"
[ft_lstmap]: https://github.com/LuigiEnzoFerrari/42School_Libft/blob/main/lst/ft_lstnew.c "lstmap"