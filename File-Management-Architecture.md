In Firebase Storage (for saving the actual binary files):

```yaml
root
  - room name (e.g. test)
    - Filename (e.g. hello.png)
```

In Firebase Firestore (the database for indexing and saving plain text):

```yaml
root
  - room name (e.g. test)
    # For files
    - random id
      - name: String (to display in the list, default to same as Filename)
      - ref: Filename (e.g. hello.png)
    # For plain text
    - random id
      - name: String or null (to display in the list, default to the selected file's name, okay to be null)
      - content: String (e.g. "Hello World")
      # there's no ref because the file is never uploaded
```

## Security

All files are readable and writable by everyone since we don't have private rooms, only public lobbies.