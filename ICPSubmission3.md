import json
from stanfordcorenlp import StanfordCoreNLP

# Start server before running
# java -mx4G -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
# Connect to server
host = 'http://localhost'
port = 9000
nlp = StanfordCoreNLP(host, port=port,timeout=15000)

# Triplets

s='Twenty percent electric motors are pulled from an assembly line'
s1='Brack Obama was born in Hawaii'
# s = input('Sentence: ')

output = nlp.annotate(s1, properties={"annotators":"tokenize,ssplit,pos,depparse,natlog,openie",
                                    "outputFormat": "json",
                                    "openie.triple.strict":"true",
                                    "openie.max_entailments_per_clause":"1"})
print(output)
output = json.loads(output)

print("The subject, object and verb/relation of the given sentence are")
for openie_result in output["sentences"]:
    triplets = openie_result['openie']
    for triplet in triplets:
        print(triplet['subject'] + ' -> ' + triplet['relation'] + ' -> ' + triplet['object'])

# WordNet
Ref: **Dive into WordNet with NLTK** on [Medium](https://medium.com/parrot-prediction/dive-into-wordnet-with-nltk-b313c480e788) by _[Norbert Kozlowski](https://medium.com/@don_khozzy)_

from nltk.corpus import wordnet as wn
# unambiguous word
wn.synsets('motorcar')

wn.synset('car.n.01').lemma_names()

# ambiguous word
wn.synsets('printer')

for synset in wn.synsets('printer'):
    print("\tLemma: {}".format(synset.name()))
    print("\tDefinition: {}".format(synset.definition()))
    print("\tExample: {}".format(synset.examples()))
    print()

for synset in wn.synsets('printer'):
    print(synset.name(), ' -> ', synset.lemmas())

## Hyponym — a more specific concept
lower in the hierarchy (machine -> printer -> **typesetting_machine**)

machine_that_prints = wn.synset('printer.n.03')
sorted([lemma.name() for synset in machine_that_prints.hyponyms() for lemma in synset.lemmas()])

## Hypernym — a more general concept.
higher in the hierarchy (typesetting_machine -> printer -> **machine**)

tree = wn.synset('tree.n.01')
# obtain parts
print(tree.part_meronyms())
# obtain substances
print(tree.substance_meronyms())

## Holonym — denotes a membership to something
engine -> car

print(wn.synset('atom.n.01').part_holonyms())
 
print(wn.synset('hydrogen.n.01').substance_holonyms())

## Meronym — denotes a part of something
plant_part -> plant

tree = wn.synset('tree.n.01')
 
print(tree.part_meronyms())
 
print(tree.substance_meronyms())

## Entailment — denotes how verbs are involved

wn.synset('eat.v.01').entailments()

## Similarity

truck = wn.synset('truck.n.01')
limousine = wn.synset('limousine.n.01')
 
truck.lowest_common_hypernyms(limousine)

print(wn.synset('entity.n.01').min_depth())

print(wn.synset('car.n.01').min_depth())

print(wn.synset('horse.n.01').min_depth())

print(wn.synset('mare.n.01').min_depth())

train = wn.synset('train.n.01')
horse = wn.synset('horse.n.01')
animal = wn.synset('animal.n.01')
atom = wn.synset('atom.n.01')
 
print("Train => Horse: {}".format(train.path_similarity(horse)))
print("Horse => Train: {}".format(horse.path_similarity(train)))
print("Horse => Animal: {}".format(horse.path_similarity(animal)))
print("Train => Atom: {}".format(train.path_similarity(atom)))
