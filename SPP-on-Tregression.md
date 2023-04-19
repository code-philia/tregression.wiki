SPP based on computational cost is now available on `Tregression`. You can also test the SPP on mutation dataset.

1. Clone the `Microbat` and go to branch `stepwiseProp`:
```
git clone https://github.com/llmhyy/microbat.git
cd microbat
git checkout stepwiseProp
```

2. Clone the Tregression and go to branch `stepwiseProp`:
```
git clone https://github.com/llmhyy/tregression.git
cd tregression
git checkout stepwiseProp
```

3. It is recommended to test the SPP on mutation dataset. You may get 40 sample of mutated projects here:
```
git clone https://github.com/ykwongaq/mutation_samples.git
```

4. Set up `Tregression` following the readme file

5. Run `Tregression` as Eclipse Application

6. Go to Windows -> Preferences -> Tregression(Defecj4j)

![image](https://user-images.githubusercontent.com/54923229/233006688-ea19ff97-4235-4adb-bb85-01e1b2503818.png)

Set `Repository Path` to the path that you clone the mutation dataset
Set `Project Name` to `math_70`
Check `Use Test Case ID`, it is because the mutation dataset use id to identify each mutation
Set `Test Case ID` to the target bug id, eg `1`. If you are using the mutation dataset above, you can set id from `1` to `40` as the mutation dataset only contain 40 samples

Note that if you want to debug other project, you need to change the configuration based on the readme file accordingly

7. After setting up the configuration, click this red cross button to load the mutation projection in `Tregression`

![image](https://user-images.githubusercontent.com/54923229/233008677-82d6c05c-99e3-48cc-a7dd-5d419ba6e0c6.png)

### Running SPP


