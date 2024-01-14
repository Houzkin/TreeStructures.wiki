# Serialize/Deserialize
It is possible to serialize and deserialize using the extension method ToSerializableNodeMap, which generates a serializable Dictionary.
```c#
string path = "Test.xml";
var tree = "ABCDEFG".ToCharArray().Select(x => new NamedNode() { Name = x.ToString() }).AssembleAsNAryTree(2);

//Convert the data held by each node to a serializable object.
var seri = tree.ToSerializableNodeMap(x=>x.Name);

//Serialize
var serializer = new XmlSerializer(typeof(SerializableNodeMap<string>));
using (StreamWriter fs = new StreamWriter(path)){
	serializer.Serialize(fs, seri);
}

//Deserialize
SerializableNodeMap<string> snm;
using (StreamReader sr = new StreamReader(path)){
	snm = (SerializableNodeMap<string>)serializer.Deserialize(sr);
}
var tr = snm.AssembleTree(x => new NamedNode() { Name = x.ToString() });
Console.WriteLine(tr.ToTreeDiagram(x => x.Name));
```

