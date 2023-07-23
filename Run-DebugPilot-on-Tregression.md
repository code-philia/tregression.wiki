SPP based on computational cost is now available on `Tregression`. You can also test the SPP on mutation dataset.

1. Clone the `Microbat` and go to branch `stepwiseProp`:
```
git clone https://github.com/llmhyy/microbat.git
cd microbat
git checkout stepwiseProp
```
Remember to update the `instrumentator.jar` by following the instruction in `Microbat`

2. Clone the Tregression and go to branch `stepwiseProp`:
```
git clone https://github.com/llmhyy/tregression.git
cd tregression
git checkout stepwiseProp
```

//TODO Xujun, leave a link for Tregression project.

3. Set up and run `Tregression` following the readme file

//TODO Xujun, leave a link for Tregression project.

4. Load Defects4j project into `Tregression` following the readme file.

### Setup Debug Pilot

1. First, set up the probability propagation method and path finding method in Window -> Preference -> Debug Pilot Setting

![image](https://github.com/llmhyy/tregression/assets/54923229/775644d6-9bb2-4063-b7fe-dfb7cfa60b1d)

Probability Propagation Methods:
* **None**: Do not propagate probability
* **ProfInfer**: Factor graph to propagate probability
* **SPP_RANDOM**: Step-wise probability propagation with random factor
* **SPP_COST**: Step-wise probability propagation with factor calculated based on computational cost
* **SPP_CF**: Step-wise probability propagation with factor calculated based on computational cost and user feedback (It is recommended)
* **SPP_RL**: Step-wise probability propagation with factor calculated based on machine learning model (Developing)
* **SPP_RL_TRAIN**: Step-wise probability propagation in training mode (for developer only)

Path Finding Method:
* **RANDOM**: Construct random path. If use RANDOM, probability propagation is not needed so that it can be set to None
* **Greedy**: Construct path based on greedy strategy
* **Dijkstra**: Construct path based on dijkstra algorithm
* **DijkstraExp**: Combination of greedy and dijkstra which give the most reasonable path 

Another thing is to set up the vm environment in `Run Configuration` -> `Eclipse Application` -> `Arguments` -> `VM Arguments`:
Please add the following argument: `-Duser.dir=<path to microbat>`, where the path should be `microbat\microbat`

![image](https://github.com/llmhyy/tregression/assets/54923229/c07b57a1-6cc6-4155-89e8-87ed1cbd7c76)

3. Generate the trace by following regular `Tregression` process

4. Select the output of the program:
* If the output is a wrong, then check the output variable and click the output button

![image](https://github.com/llmhyy/tregression/assets/54923229/062414d2-26ef-4d64-9885-2418ab1d7172)

* If the last node is already in the wrong branch, then please select control button and then click the output button

![image](https://github.com/llmhyy/tregression/assets/54923229/d1c8f048-284a-46dc-8c0b-22da0dec0414)

5. Click the debug pilot button on tool bar to construct a path

![image](https://github.com/llmhyy/tregression/assets/54923229/9d5d33c3-5b26-409d-b741-9d8f82ec3dfd)

6. In the path view, you can observer the suggested path.

![image](https://github.com/llmhyy/tregression/assets/54923229/3152d8ad-df47-47a6-979c-b14a9dfec62c)

7. Please follow the path to check is the feedback accurate. If an inaccurate feedback is given, you can give the ground truth feedback. Debugpilot will assume the target step is the first wrong prediction, such that every step before the target step will be considered as accurate.

8. Continue the process until the root cause is found

### Recommended Bug

Here are some recommended bug sample from Defects4j Lang to test SPP:
* Lang 22: It demonstrates a standard usage of SPP
* Lang 61: It shows that SPP tends to give WRONG_PATH recommendation
* Lang 44: It demonstrates SPP able to handle omission bug
* Lang 45: It show a special case that SPP may fail because the Inputs and Outputs are ambiguous
* Lang 7 & 40: It shows some very simple example of debugging, which just require one or two feedbacks.

#### Python server

Please ignore this part if you are not going to set up your own server.

Since we need to reply on PAC to perform dimension reduction, which is implemented by python, we need to start a python server for that. Please install the the package using anaconda `conda env create -f <path to environment.yml>`. The environment yaml file is located at `microbat\microbat\Python_Server\environment.yml`

Also we will extract word embedding, please download the word dataset file from https://dl.fbaipublicfiles.com/fasttext/vectors-wiki/wiki.en.zip and place the `.bin` file into folder `microbat\microbat\Python_Server\fasttext`

If the link above does not work, you may download the model from https://fasttext.cc/docs/en/pretrained-vectors.html and select for `English bin+text`

![image](https://github.com/llmhyy/tregression/assets/54923229/7a4f640d-625e-4ede-b08c-530ca9709463)

Then start the server python executing the following commend:
```
cd microbat\microbat\Python_Server
python SimModelServer.py
```

Check if the server is running successfully:

![image](https://github.com/llmhyy/tregression/assets/54923229/3b64f77e-72cb-4cc5-b83c-5c85682ddab3)