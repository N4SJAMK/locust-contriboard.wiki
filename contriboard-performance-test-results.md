#Performance tests


| DATE | API.v | IO.v | Client.v|Conf.Num.| Slaves |   |RPS| Users| Hatch rate user/s | Failures %| 
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 28/07/15| 1.4.98 | 1.002 | 14.99 | Config 1 | 3 |    |266| 500 | 3  | 10 |

# Configuration

## Config 1

### Environment specification

   * 2 Api's on different machines

   * Client on its own machine

   * IO on its own machine
 
   * MongoDB on its own machine

   * Redis on its own machine

 
**Machine type: Amazon t2.micro**
   
  * 1 vCPU
    
  * 1 GiB Memory


 [Link to foreman wiki](https://github.com/N4SJAMK/documentation/wiki/Building-up-testing-environment)

### Test specification

 Test script version
 
 Locust version




