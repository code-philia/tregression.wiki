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
3. Set up and run `Tregression` following the readme file

4. Load Defects4j project into `Tregression` following the readme file.

### Running SPP

1. To run SPP, you need to first initialize the `Inputs` and the `Outputs` of the test case. `Inputs` are the input variables of the test case, which assumed to be correct. `Outputs` are the output variables of the test case, which assumed to be wrong. 

To specify which variables are the `Inputs`, please go to `Step Property` view, and select the variables that you are sure to be correct, and then click the `inputs` button.

![image](https://user-images.githubusercontent.com/54923229/233014478-3b1e0334-76de-468e-83ba-0edfd3f75cfa.png)

To specify which variables are the `Outputs`, please go to `Step Property` view, and select the variables that you are sure to be wrong, and then click the `outputs` button.

![image](https://user-images.githubusercontent.com/54923229/233014809-70bfa4a3-81a5-470d-aaa7-048cdcbe7a47.png)

If the step is on the wrong branch, You should specify it by clicking the `control` button and then click the `Output` button without selecting any variables.

![image](https://github.com/llmhyy/tregression/assets/54923229/9bf52357-b089-4773-ab76-fa8d081bae8e)

You can also click the `IO` button to check which variables you selected and click `clear` button to erase all the variables that you select

2. After selecting the `Inputs` and `Output`, you may click the `stepwise propagation` button to start the SPP process

![image](https://user-images.githubusercontent.com/54923229/233015481-a6b53ec0-e17a-4c10-ba44-3d988f89654f.png)

3. Recommended path will be printed on console, you may follow the action to interact with `Tregression` util you find the root cause. 

4 Here are some recommended bug sample from Defects4j Lang to test SPP:
* Lang 22: It demonstrates a standard usage of SPP
* Lang 61: It shows that SPP tends to give WRONG_PATH recommendation
* Lang 44: It demonstrates SPP able to handle omission bug
* Lang 45: It show a special case that SPP may fail because the Inputs and Outputs are ambiguous
* Lang 7 & 40: It shows some very simple example of debugging, which just require one or two feedbacks.

Sometimes, SPP can lead you to the root cause even it locate the root cause wrongly, because the real root cause may lie on the pathway to the wrongly proposed root cause.

5. When trying another bug sample, please terminate `Tregression` and run it again.

Since SPP is still in development, if you encounter any bug or engineer problem, please submit an issue.