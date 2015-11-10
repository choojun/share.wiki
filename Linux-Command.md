Linux Command

### Replace colon to dash for files
```
find . -name "*:*" -exec rename 's|:|-|g' {} \;
```