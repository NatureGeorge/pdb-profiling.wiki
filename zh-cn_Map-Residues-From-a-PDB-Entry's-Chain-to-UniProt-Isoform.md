## 流程

1. 输入: 链标识符
    * OPTION_1: `<PDB Entry ID><PDB Entity ID><PDB Author Chain ID>` (e.g. `{pdb_id: 6a8r, entity_id: 1, chain_id: B}`)
    * OPTION_2: `<PDB Entry ID><PDB Struct Asym ID>` (e.g. `{pdb_id: 6a8r, struct_asym_id: A}`)
    * NOTE: `{pdb_id: 6a8r, entity_id: 1, chain_id: B, struct_asym_id: A}, {pdb_id: 6a8r, entity_id: 1, chain_id: A, struct_asym_id: B}`
2. 外部资源: 通过`SIFTS`检索相应的UniProt可变剪切体
    * 将PDB-Chain实例映射到相应的UniProt可变剪切体，考虑以下属性:
        * **identity** (序列识别得分来自于PDB Entity的SEQRES和UniProt可变剪切体序列的比对)
        * **mapped range/coverage*** (匹配上的范围)
3. 定义这些映射结果的最佳可变剪切体
    * 按`identity`排序，如果相同，则按`coverage length`排序。选择`identity`或`coverage length`最大的一个
    * 如果`identity`和`coverage length`不能定义最佳的可变剪切体，选择UniProtKB定义的规范(canonical)序列
4. 获取PDB角度和UniProt角度的映射范围
    * 在理想情况下，两个范围的长度相同，并且在每个范围内只包含一个片段
    * 对于那些多片段映射范围:
        * 我们可以把它们分为三类：`Insertion`, `Deletion` and `Insertion&Deletion`
        * 我们可以检查映射是否是反向匹配或者是否是分段重复匹配的结果
    * 对于那些长度不等的映射范围，我们可以重新进行序列匹配，也可以从PDBe Graph DataBase中检索残基水平的映射细节，从而得到长度相等的新映射范围
5. 过滤不符合用户要求的数据
    * e.g. 筛选掉`identity`小于0.9或段重复匹配的记录
6. 外部资源: 检索`PDBe`提供的相应的残基水平信息，对于我们拥有的每个残基，获取特定链实例的以下信息:
    * `residue_number`: SEQRES中该残基的索引，从1开始赋值
    * `author_residue_number`: 作者定义的残基索引
    * `author_insertion_code`: 作者定义的残基插入代码（罕见情况，例如`1jxq`）
    * ...
7. 整合步骤4-5和步骤6收集的信息
    * 步骤4-5中的`pdb range`的结果是`residue_number`的一个序列段被序列化后的区间格式，因此我们可以反序列化`pdb range`，并为这些残基得到相应的`author_residue_number`和`author_insertion_code`。同时，步骤4中的`unp range`结果也被反序列化。因此，我们可以将由PDB数据资源提供方定义的残基标识符与每个UNP残基对应起来

## PDB2UNP (via PDBe Graph Database)

pass

## PDB2UNP (via PDBe REST API)

pass