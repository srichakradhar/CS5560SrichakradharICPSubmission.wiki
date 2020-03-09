# 20 News Groups dataset from sklearn open source
```
from sklearn.datasets import fetch_20newsgroups

dataset = fetch_20newsgroups(shuffle=True, random_state=1, remove=('headers', 'footers', 'quotes'))
documents = dataset.data
```

# Loading gensim and nltk libraries
```
import re
import string
import nltk
from gensim import corpora, models, similarities
from nltk.corpus import stopwords
from nltk.stem.porter import PorterStemmer
import pandas as pd
import numpy as np
```

# Data Pre-processing
### We will perform the following steps:
* Tokenization: Split the text into sentences and the sentences into words. Lowercase the words and remove punctuation.
* Words that have fewer than 3 characters are removed.
* All stopwords are removed.
* Words are lemmatized — words in third person are changed to first person and verbs in past and future tenses are changed into present.
* Words are stemmed — words are reduced to their root form.
```
documents_df = pd.DataFrame(documents, columns=['Headline'])
```
# Helper functions
```
def initial_clean(text):
    """
    Function to clean text-remove punctuations, lowercase text etc.
    """
    text = re.sub("[^a-zA-Z ]", "", text)
    text = text.lower()  # lower case text
    text = nltk.word_tokenize(text)
    return (text)


stop_words = stopwords.words('english')
stop_words.extend(['news', 'say','use', 'not', 'would', 'say', 'could', '_', 'be', 'know', 'good', 'go', 'get', 'do','took','time','year',
'done', 'try', 'many', 'some','nice', 'thank', 'think', 'see', 'rather', 'easy', 'easily', 'lot', 'lack', 'make', 'want', 'seem', 'run', 'need', 'even', 'right', 'line','even', 'also', 'may', 'take', 'come', 'new','said', 'like','people'])

def remove_stop_words(text):
     return [word for word in text if word not in stop_words]


stemmer = PorterStemmer()
def stem_words(text):
    """
    Function to stem words
    """
    try:
        text = [stemmer.stem(word) for word in text]
        text = [word for word in text if len(word) > 1] # no single letter words
    except IndexError:
        pass

    return text


def apply_all(text):
    """
    This function applies all the functions above into one
    """
    return stem_words(remove_stop_words(initial_clean(text)))
```

# Headlines DataFrame
```
documents_df.head(5)
```

# clean reviews and create new column "tokenized"
```
import time
t1 = time.time()
documents_df['tokenized_headline'] = documents_df['Headline'].apply(apply_all)
t2 = time.time()
print("Time to clean and tokenize", len(documents_df), "Headline:", (t2-t1)/60, "min") #Time to clean and tokenize 3209 reviews: 0.21254388093948365 min

print('\n')
print("Headlines with their respective tokenized versions:" )
print(documents_df.head(5))
``` 

#LDA
```
import gensim
import pyLDAvis.gensim
```
# Create a Gensim dictionary from the tokenized data
```
tokenized = documents_df['tokenized_headline']
```
# Creating term dictionary of corpus, where each unique term is assigned an index.
```
dictionary = corpora.Dictionary(tokenized)
```
# Filter terms which occurs in less than 1 headline and more than 80% of the headlines.
```
dictionary.filter_extremes(no_below=1, no_above=0.8)
```
# convert the dictionary to a bag of words corpus
```
corpus = [dictionary.doc2bow(tokens) for tokens in tokenized]
print(corpus[:1])
print()
print([[(dictionary[id], freq) for id, freq in cp] for cp in corpus[:1]])

```
# LDA with 10 topics and 3 words 

```
ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 10, id2word=dictionary, passes=15)
```
# saving the model
```
ldamodel.save('model_10_3.gensim')
topics = ldamodel.print_topics(num_words=3)
print('\n')
print("Now printing the topics and their composition")
print("This output shows the Topic-Words matrix for the 7 topics created and the 4 words within each topic")
for topic in topics:
   print(topic)
```

# LDA with 5 topics and 5 words

```
ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 5, id2word=dictionary, passes=15)
```
# saving the model
```
ldamodel.save('model_5_5.gensim')
topics = ldamodel.print_topics(num_words=5)
print('\n')
print("Now printing the topics and their composition")
print("This output shows the Topic-Words matrix for the 7 topics created and the 4 words within each topic")
for topic in topics:
   print(topic)
```

# finding the similarity of the first headline with topics
```
print('\n')
print("first headline is:")
print(documents_df.Headline[0])
get_document_topics = ldamodel.get_document_topics(corpus[0])
print('\n')
print("The similarity of this review with the topics and respective similarity score are ")
print(get_document_topics)
```

# visualizing topics for 10 topics and 3 words
```
lda_viz = gensim.models.ldamodel.LdaModel.load('model_10_3.gensim')
lda_display = pyLDAvis.gensim.prepare(lda_viz, corpus, dictionary, sort_topics=True)
pyLDAvis.enable_notebook()
pyLDAvis.display(lda_display)
```
![10_3](https://user-images.githubusercontent.com/1732922/76185107-565dc600-619c-11ea-9ec4-15808409229b.png)

# visualizing topics for 5 topics and 5 words

```
lda_viz = gensim.models.ldamodel.LdaModel.load('model_5_5.gensim')
lda_display = pyLDAvis.gensim.prepare(lda_viz, corpus, dictionary, sort_topics=True)
pyLDAvis.display(lda_display)
```
![5_5](https://user-images.githubusercontent.com/1732922/76185649-ccaef800-619d-11ea-89bf-4c356f9d9768.png)

# Observations
1. More words are included in each topic when less number of topics are used.
2. Diverse distribution of words is considered in case of less number of topics
3. number of topics and number of words are hyper-parameters that needs to be experimented with and adjusted as seems fit.
4. As the number of topics changes, the distribution of words is affected in the same corpus
5. As the number of words increase, the diversity of the topics decreases.
