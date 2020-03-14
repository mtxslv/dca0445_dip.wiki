Let's suppose our code `hello.cpp` are in a folder called `example_codes` and a test image `biel.png`in in `/example_images`. The `make` file is in the main folder `PDI`, instead.  Let's see the file tree:  
>/PDI  
>>/example_codes  
>
>>>hello.cpp  
>
>>/example_images  
>>>biel.png  
>
>>make 

Suppose we are in the folder `/PDI`. In order to make the "executable file" `hello`, we run the following line:

`make example_codes/hello` 

Notice the `make` file will construct a `hello` file inside `/PDI/example_codes/`. Our new folder tree becomes:
>/PDI  
>>/example_codes  
>
>>>hello.cpp  
>>>hello  
>
>>/example_images  
>>>biel.png  
>
>>make 

Now, in order to run `hello`, run the line 

`./example_codes/hello example_images/biel.png`

A small window with a child picture shall appear. :)

