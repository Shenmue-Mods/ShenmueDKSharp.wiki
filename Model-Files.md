# Model Examples
## Namespace
```csharp
using ShenmueDKSharp.Files.Models;
```

## MT7 Examples
### MT7 reading example
```csharp
using ShenmueDKSharp;
using ShenmueDKSharp.Files.Models;
	 
public void ReadMT7(string filename)
{
  MT7 mt7 = new MT7(filename);
  foreach(ModelNode node in mt7.GetAllNodes())
  {
    foreach(MeshFace face in node.Faces)
    {
      face.GetFloatArray(node, Vertex.VertexFormat.VertexNormalUV)
    }
  }
}
```
### MT7 exporting example
```csharp
using ShenmueDKSharp;
using ShenmueDKSharp.Files.Models;
	 
public void ExportMT7(string mt7Filepath, string objFilepath)
{
  MT7 mt7 = new MT7(mt7Filepath);
  OBJ obj = new OBJ(mt7);
  obj.Write(objFilepath);
}
```

## MT5 Examples
### MT5 reading example
```csharp
using ShenmueDKSharp;
using ShenmueDKSharp.Files.Models;
	 
public void ReadMT5(string filename)
{
  MT5 mt5 = new MT5(filename);
  foreach(ModelNode node in mt5.GetAllNodes())
  {
    foreach(MeshFace face in node.Faces)
    {
      face.GetFloatArray(node, Vertex.VertexFormat.VertexNormalUV)
    }
  }
}
```
### MT5 exporting example
```csharp
using ShenmueDKSharp;
using ShenmueDKSharp.Files.Models;
	 
public void ExportMT5(string mt5Filepath, string objFilepath)
{
  MT5 mt5 = new MT5(mt5Filepath);
  OBJ obj = new OBJ(mt5);
  obj.Write(objFilepath);
}
```
