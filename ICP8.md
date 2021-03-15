1.Description of the ICP

In this ICP, we will extract subject-object-verb triplets from some text abstracts, construct their ontologies in Protégé, and view them using WebVOWL.

<img src="https://user-images.githubusercontent.com/77996454/111199744-60788880-8597-11eb-9a85-45f268829ceb.png" alt="alt text" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77996454/111199781-6b331d80-8597-11eb-918b-8c843764fa5d.png" alt="alt text" width="700" height="350">

First, our code. This is a simple task: open the desired file, use spaCy to perform the NLP extraction, and print the results. The texts I am using are the same as in ICP5, concerning the nature of quantum physics and consciousness.
These are the extracted triples from the first abstract.

<img src="https://user-images.githubusercontent.com/77996454/111200206-df6dc100-8597-11eb-93af-c92a065adb97.png" alt="alt text" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77996454/111200232-e4327500-8597-11eb-850a-7602de76f659.png" alt="alt text" width="700" height="350">
 
Here are the extracted triples from the second abstract.
<img src="https://user-images.githubusercontent.com/77996454/111202884-c7e40780-859a-11eb-8427-e5bb259927d8.png" alt="alt text" width="700" height="350">


 
I received fewer triplets than I had anticipated. As an experiment, I wrote a brief story and ran it through the code. I received more triplets than previous trials:
 
Now it is time to construct the ontology for these abstracts. I've chosen the `abs3.txt', since I think it is the most apt for an ontology web. Using Protégé, I will render both the subjects and objects as class objects, while the verbs will function as object and data properties.

<img src="https://user-images.githubusercontent.com/77996454/111200264-ebf21980-8597-11eb-8869-3722bb44999e.png" alt="alt text" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77996454/111200288-f3192780-8597-11eb-9d1b-77175ff395bc.png" alt="alt text" width="700" height="350">

After defining the objects and properties, and linking them via their triplet relationships, the resulting ontological web looks like this:

<img src="https://user-images.githubusercontent.com/77996454/111203294-34f79d00-859b-11eb-9bc0-fa2c0b86047b.png" alt="alt text" width="700" height="350">

4. Video is provided in the Code file

5. Conclusion

This is an awesome visualization of the abstract. An ontology created from an entire paper would appear much denser. I think for the architecture to be as accurate as possible, a weighing system should consider the number of times a particular triplet appears, and give more frequent triplets more importance.