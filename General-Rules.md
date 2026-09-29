# Coding
- Use a static function whenever is possible (must not appered in the header).
- All functions in the header should be organized like the files.
- The function must not be named `ft_*.c`.
- Try to comment as much as possible on the functions.
- Comments should be in a format similar to :
```c
/**
 * @brief Copy the first size-1 characters of a source to a destination and
 * finish with \0.
 * @details If the source size is less than size-1, copy the source to the destination.
 * @param dst the destination
 * @param src the source
 * @param size the number of character copied.
 * @return Source size.
 * @warning Destination size is not verified.
 */
int	ft_strlcpy(char *dst, const char *src, int size){}
```

# Project Managment
- A branch must be created for each feature.
- Merge on the `main` branch as soon as a feature is done.
- Commit title must be formated like `KEY_WORD: commit title` with the followings key_words :
  - **ADD**
  - **UPDATE**
  - **REMOVE**
  - **FIX**
  - **WIP** (Work In Progress)
```bash
git commit -m 'KEY_WORD: commit title' -m 'commit description'
```
