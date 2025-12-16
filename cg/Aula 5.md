# Object Shape Encoding

## Conceito

Como vamos codificar os dados da malha de triângulos

## Vertex-Vertex Mesh

É um método de representação de modelos 3D onde a estrutura de um objeto é definida por um conjunto de vértices e suas ligações

- Vértice (x, y, z)
- Conectividade: Como a lista de vizinhos do vértice é salva, as faces e arestas ficam implícitos.

# Face-Vertex Meshes

É um método que guarda vértices e definições explícitas das faces (indices no vertex array)

- Vertex Buffer - Array com as coordenadas
- Face List (Index Buffer) - Grupo de tres indices (Triangulos) referenciando o Vertex Buffer

Podem existir buffers extras com informações como cores, a normal e coordenadas de textura

|   |   |   |
|---|---|---|
|Aspect|Vertex‑Vertex Mesh|Face‑Vertex Mesh|
|**Data stored**|Only vertex positions (edges implicit)|Vertices **and** explicit face indices|
|**Memory usage**|Typically lower for simple connectivity|Higher due to additional index buffer|
|**Flexibility**|Less direct control over individual faces|Easy to modify, add, or remove specific triangles|
|**Performance**|May require extra computation to infer faces|Faster rendering pipelines that use index buffers|
|**Typical use‑cases**|Procedural generation, simple primitives|General‑purpose models, OBJ files, GPU‑driven rendering|