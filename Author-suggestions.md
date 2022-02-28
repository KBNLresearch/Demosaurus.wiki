With the publication as context, the user can search for authors (contributors) by name. 
Firstly, the name is normalized and matched against a database with normalized name variants to obtain a list of candidate authors. 
The candidates are then assigned scores for several attributes:
* **Genre**
  The genre of the context publication is compared to known genres that author has published in. Genre-score is currently implemented as the cosine distance between orthogonal (or multi-hot) vectors representing all genres. If the author only published in that same genre, the score will be high. If they published in other genres as well, it will be lower. If they never published in this genre, it will be zero. A future improvement that we have in mind is to use co-occurrence of genres within authors to create embeddings. This would arguably result in more accurate scores. 
* **Role**
  Typically, every contributor is assigned a role: either author, illustrator, translator etc. 
Like genre-score, the role-score is currently implemented as the cosine distance between orthogonal (or multi-hot) vectors representing all roles. 
* **Year of publishing** 
  A normal distribution (mean and variance) is fitted against the author's known earlier publication. The probability of the new publication's year of publishing is computed and normalized by the mean of the distribution. 

For every score, a confidence score is also computed as `confidence = known / (known + 20)` where `known` is the number of attributes that we known about that author. The rationale is that you need approx. 20 datapoints to make a somewhat reliable estimate (50% sure). This bit could be improved with a more reliable confidence mechanism. 

The scores are combined into one overall score by taking a weighted average of the partial scores, weighted by their respective confidence. This combined score is used to rank all candidates to present them to the cataloguer. In the future, we would like to experiment with Machine Learning models to obtain a ranking. 
