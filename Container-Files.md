# Container Examples
## Namespace
```csharp
using ShenmueDKSharp.Files.Containers;
```

## AFS Examples
### Unpacking
```csharp
public void ExtractAFS(string afsFilepath, string folder)
{
  AFS afs = new AFS(afsFilepath);
  afs.Unpack(folder);
}
```
### Unpacking with IDX
```csharp
public void ExtractAFSWithIDX(string afsFilepath, string idxFilepath, string folder)
{
  AFS afs = new AFS(afsFilepath);
  IDX idx = new IDX(idxFilepath);
  afs.MapIDXFile(idx);
  afs.Unpack(folder);
}
```
### Packing
```csharp
public void PackAFS(string afsFilepath, List<string> filepaths)
{
  AFS afs = new AFS();
  afs.Pack(filepaths);
  afs.Write(afsFilepath);
}
```

## GZip Examples
### Unpacking
```csharp
public void ExtractGZ(string gzFilepath, string folder)
{
  GZ gz = new GZ(gzFilepath);
  gz.Unpack(folder);
}
```
### Packing
```csharp
public void PackGZ(string gzFilepath, string filepath)
{
  GZ gz = new GZ();
  gz.Pack(filepath);
  gz.Write(gzFilepath);
}
```

## IPAC Examples
### Unpacking
```csharp
public void ExtractIPAC(string ipacFilepath, string folder)
{
  IPAC ipac= new IPAC(ipacFilepath);
  ipac.Unpack(folder);
}
```
### Packing
```csharp
public void PackIPAC(string ipacFilepath, List<string> filepaths)
{
  IPAC ipac = new IPAC();
  ipac.Pack(filepaths);
  ipac.Write(gzFilepath);
}
```

## PKF Examples
### Unpacking
```csharp
public void ExtractPKF(string pkfFilepath, string folder)
{
  PKF pkf = new PKF(pkfFilepath);
  pkf.Unpack(folder);
}
```
### Packing
```csharp
public void PackPKF(string pkfFilepath, List<string> filepaths)
{
  PKF pkf = new PKF();
  pkf.Pack(filepaths);
  pkf.Write(pkfFilepath);
}
```

## PKS Examples
### Unpacking
```csharp
public void ExtractPKS(string pksFilepath, string folder)
{
  PKS pks = new PKS(pksFilepath);
  pks.Unpack(folder);
}
```
### Packing
```csharp
public void PackPKS(string pksFilepath, List<string> filepaths)
{
  PKS pks = new PKS();
  pks.Pack(filepaths);
  pks.Write(pksFilepath);
}
```

## SPR Examples
### Unpacking
```csharp
public void ExtractSPR(string sprFilepath, string folder)
{
  SPR spr = new SPR(sprFilepath);
  spr.Unpack(folder);
}
```
### Packing
```csharp
public void PackSPR(string sprFilepath, List<string> filepaths)
{
  SPR spr = new SPR();
  spr.Pack(filepaths);
  spr.Write(sprFilepath);
}
```

## TAD/TAC Examples
### Unpacking
```csharp
public void ExtractTAC(string tadFilepath, string tacFilepath, string folder)
{
  TAD tad = new TAD(tadFilepath);
  tad.Unpack(tacFilepath, folder);
}
```
### Packing
```csharp
public void PackTAC(string tadFilepath, string tacFilepath, List<TADEntry> entries)
{
  TAD tad = new TAD();
  tad.Pack(tacFilepath, entries);
  tad.Write(tadFilepath);
}
```
### Extract single file from TAC
```csharp
public void ExtractFile(string tadFilepath, string searchFile, string outputFile)
{
  TAD tad = new TAD(tadFilepath);
  TAC tac = new TAC(tad);
  byte[] fileBuffer = tac.GetFileBuffer(searchFile);
  using(FileStream stream = new FileStream(outputFile, FileMode.Create))
  {
    stream.Write(fileBuffer, 0, fileBuffer.Length);
  }
}
```