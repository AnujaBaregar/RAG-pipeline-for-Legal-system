Conclude with the results here. Include the insights gained about the data, model pipeline, 
the RAG process and the results obtained.       
 
The main objective of this assignment is to process and analyse a collection text files 
containing legal agreements (e.g., NDAs) to prepare them for implementing a Retrieval
Augmented Generation (RAG) system. This Assignment is divided into below parts - - Data Loading   - Data Chunking - Vector Embedding - RAG Chain Creation - RAG evaluation 
 
1. Data Loading   
   - All the text files having json format were loaded and pre-processed to remove the 
stopwords, email id, phone no and special characters using nltk 
   -  EDA was performed to get 20 most occurring and 20 least occurring words 
   -  Observed the similarity at document level using TFIDF as below: 
      1. similarity among the first 10 documents:        
          a. diagonal similarities represent the same document      
          b. document 1 shares very weak similarity with document 7 while it shares a moderate 
similarity with document 8 compard to others      
          c. document2 shows strong similarity with document 8 which is 0.515 which is the 
highest in this matrix while document 2 shares very weak similarity with document 1 which 
is 0.2 and that is the lowest in this matrix indicating these are very dissimilar documents        
          d. document 8 shares very strong similarity with document2 with score - 0.515 also 
shares moderately strong similarity with document 4 with score 0.464 and good similarity 
with document 9 and 10 with 0.339 and 0.216       
          e. document 5 looks very dissimilar from other documents with very low score of 
0.0        
        2. similarity among the random 10 documents: 
          a. document 177, 167, 687 and 153 look very dissimilar from other mentioned random 
documents which do NOT share a similarity score > 0.0 with any other document              
          b. document 235, 453, 456,578, 339 and 378 share moderate similarity with other 
documents with score greater than 0.1. 
 
2. Data Chunking: 
   - Using Text splitter from Lang chain the documents were divided into chunks at paragraph, 
sentence, words and character level. Total 689 chunked docs were created.   
 
3. Vector Embedding: 
   - These chunks were converted to vectors using HuggingFaceEmbeddings 
   - We decided to go with “HuggingFaceEmbeddings” as its cost effective and gives more 
options to explore.       
   - Total 384 embeddings were created of length 69040 
   - These vectors were stored using Chroma_db using manually creating collections  and 
client for connection. 
   - We have chosen the option to write vector Dbs locally as its cost effective and good 
option to explore and learn 
   - These embeddings can be retrived using Retrieval function 
 
4. RAG Chain Creation 
   - For all the question set , we created metadata(source, page no etc)  and documents 
   - prompt was created with below guidelines :     
        a. Maximum 120 words.      
        b. Use ONLY the provided context to answer the question.      
        c. If the context does NOT contain the answer,reply ONLY:"I don’t know based on the 
provided context."     
        d. Be concise, factual, and directly answer the question.     
        e. Do NOT use outside knowledge.      
        f. Do NOT explain your reasoning or internal process.      
   - Use the RAG chain to generate answer for a question and provide source documents       
   - for ease of processing RAG pipeline was executed for 100 questions.      
 
5. RAG evaluation     
   -  Response of RAG pipeline was evaluated using  Rouge, Ragas and Bleu scores.      
   -  Average BLEU: 0.005126297782205537 0.5% Indicates answers hardly overlap (even at 
the token level) with the reference / ground-truth answers or retrieval is returning weak or 
irrelevant context             
   - Avg ROUGE-1: 0.17709866957037448, Avg ROUGE-2: 0.025396927709782427 and Avg 
ROUGE-L: 0.1072987396284058 indicates – model may have missed important details, talks 
around the answer instead of directly answering, retrieval is weak, the LLM is paraphrasing 
heavily or answers are not following the same logical content or structure as the ground
truth answers.               
   - Ragas :          
          a. 'faithfulness': 0.5669 - Moderate/High. Over half of the 
              generated claims are directly supported by the retrieved 
              context.                   
          b.'answer relevancy': 0.0892 indicates Reflects strict        prompt constraints that 
prioritize brevity and I don know safety over lengthy explanations.       
          c.'context precision': 0.0483                  
          d. 'context recall': 0.2750 Indicates Growth Area. The system 
              sometimes misses the specific "legal needle" in the 70k-chunk haystack.             
 
Observation : 
   - Overall observation is RAG is having a retrieval problem which could have been corrected 
using OpenAI model instead of hugging face, chunk size : 300-500 and overlap of max 100 
options. 
   
 
 
 
 
