> Note that the volume and catalog was created using the Databricks GUI. The corpus, "OmniCorp_Handbook_Challenge V2.pdf" was uploaded manually.

# Chunking
In this case, because the corpus consists of a single unstructured file, the chunking method was simple: a chunk of 1024 characters with an overlap of 256 to preserve meaning. This avoids unnecessary bottlenecks at the chunking stage. Turns out, from the corpus, there were about 38 chunks created.

According to this [substack](https://theprincipledengineer.substack.com/p/its-a-chunking-lie?r=2ivi0a), chunk size is the primary factor, not chunking strategy, in RAG retrieval quality. 

In this case, because the corpus is simply 1 document, and generally each page covers a different topic, for almost any question a user asks, assuming that the questions are akin to the example questions, as in they are one question per query, there are 3 possible outcomes: 
1. one chunk contains the answer
2. the answer is in between 2 chunks
3. the answer is in one chunk but is modified later on, in a 2nd chunk
4. the answer is in two chunks but is modified later on, in a 3rd chunk
5. same as 4. however the modification is contained in 2 chunks therefore 4 chunks total (unlikely)

Thus, retrieving 4 chunks per query should be enough, however, the current application retrieves at most 5 chunks per query as a safeguard. Additionally, the chunk overlap size is also kept slightly larger as a safeguard to avoid losing meaning between 2 different chunks. One problem with this, however, is that pages that do not contain the answer are reported as containing the answer. For example, if a query is answer on one page, on one chunk, there may be instances where other page numbers and chunks are reported as well. It is important to note, however, that page numbers are sorted by relevance, thus, if HR needs to ensure that the answer provided by the RAG is true, then they should start with the first reported page number.

# Uploading to Unity Catalog Table
A Unity Catalog allows for account-level governance. For an enterprise application, this is an important layer of security.
Spark was also used here. In this case, it is likely overkill, however, it integrates well with Databricks. As well, it can accommodate any inflation in table size during ML exploration. 

# Vector Search Using an Embeddings Model
From the Databricks documentation, there are 3 models that are recommended for RAG. I believe any of the 3 would work for these purposes. `databricks-bge-large-en` was chosen in this case because it is fast and uses the least resources while completing the task at hand. `databricks-qwen3-next-80b-a3b-instruct` is designed to handle ultra-long contexts, and `databricks-gte-large-en` has an unnecessarily large embedding window (8192 tokens as opposed to 512 tokens). 

# The Generative Model
The LLM for this section was a text-only model, as in this case that is all that would be needed. Using a heavyweight model may slow down the search retrieval unnecessarily. 

# Results from Parameter Tuning
These results are contained in `testing.json`. These results also give a general sense of how the model answers queries. 

# AI Usage
Genie AI was used for parameter tuning and testing. Databricks also has an autocomplete LLM. All AI generated content was reviewed as there is a possibility of incorrect assumptions due to incorrect context by AI. 

# TO DO 
- Create a script to upload files to volume from local. 
- Experiment with chunking method.
- More detailed parameter tuning.


