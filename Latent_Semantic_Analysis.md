- LSA is a technique in nlp, in particularly distributional semantics 
- It analyzes the relation between a set of documents and terms they contain by producing a set of concepts related to documents and terms 
- LSA assumes that words that are close in meaning will occur in similar pieces of text 
- A matrix containing word count for paragraph is constructed from a large piece of text and a mathematical technique called **singular value decomposition**(SVD) is used to decrease the number of rows while preserving the similarity structure among columns 
- Paragraphs are then compared by taking the cosine of the angle between the two vectors formed by any two columns 
- Values close to 1 represents very similar paragraphs while values close to 0 represents dissimilar paragraphs 
- In the context of its application to information retrieval it is some times called **latent semantic indexing** 
- **Occurrence Matrix**: LSA uses term document matrix which describes the occurrence of terms in the document. It is a **sparse matrix** whose rows correspond to terms and columns represent documents 
- **Rank lowering**: After the construction of Occurrence matrix LSA find low rank approximation to the term document matrix. There are various reasons for these approximations 
  - Term document frequency is two large for the computing resources, noisy and sparse 
- The consequence of rank lowering is that some dimensions are combined and depend on more than one term <br>
{(car), (truck), (flower)} --> {(1.3452 * car + 0.2828 * truck), (flower)}
-Rank lowering is expected to merge the dimensions associated with terms that have similar meaning 
## Mathematical Equations:<br>
## Applications:
- Compare the documents in low dimension space(data clustering, document classification)
- Find relation between terms(synonyms and polysemy)
- Given a query of terms translate it into low dimension space and find matching documents(information retrieval)
## Limitations:
- The resulting dimensions might be difficult to interpret. <br>
For instance, in  {(car), (truck), (flower)} ↦ {(1.3452 * car + 0.2828 * truck), (flower)}
the (1.3452 * car + 0.2828 * truck) component could be interpreted as "vehicle".<br>
However, it is very likely that cases close to {(car), (bottle), (flower)} ↦ {(1.3452 * car + 0.2828 * bottle), (flower)}
will occur. This leads to results which can be justified on the mathematical level, but have no interpretable meaning in natural language.
- LSA can only partially capture polysemy 