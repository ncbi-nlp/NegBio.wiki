1. **TypeError: convert_trees() got an unexpected keyword argument 'add_lemmas'**

   Please install `JPype1`. Stanford CoreNLP lemmatizer is only supported for the jpype backend.

2. **jpype fails when using NegBio in flask**

   If JPype fails within the Stanford Dependencies python library when wrapped in a flask app, please modify the `JPypeBackend.py` file to attach the thread to the JVM. Here is the version provided by @staplet3: [JPypeBackend.py.zip](https://github.com/ncbi-nlp/NegBio/files/2944001/JPypeBackend.py.zip). Changes start on line 45.
   ```python
   num_thread = jpype.isThreadAttachedToJVM()
   if num_thread is not 1:
     jpype.attachThreadToJVM()
   ```

3. **Are there any plans to make it possible to add additional types to the phrases folder?**

   We don't plan to add more types in the near future.
