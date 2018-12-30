# Adding textures with directory search
This will search the whole directory recursively for TEXN files and add them to the database.
```csharp
public void AddTextures(string folder)
{
  TextureDatabase.SearchDirectory(folder);
}
```

# Find texture
For finding a texture you need the texture ID and name.
- In [MT7](https://wulinshu.com/wiki/index.php/MT7) these are found in the texture entry list.
- In [MT5](https://wulinshu.com/wiki/index.php/MT5) these are found in the NAME segment which is inside the TEXD segment.
```csharp
public TEXN GetTexture(UInt64 idName)
{
  return TextureDatabase.FindTexture(idName);
}
```

# Clear the database
This will delete all the texture entries.
```csharp
TextureDatabase.Clear();
```
