# **EXP 16**
## Experiment 16 : Audio in and out all pass (Mul 4)
![](https://cloud.githubusercontent.com/assets/2521843/21117070/2e32d142-c0b0-11e6-9639-a7fc8e98caff.png)
# **EXP 17**
## Experiment 17 : Echo Synthesizer with fixed delay
![](https://cloud.githubusercontent.com/assets/2521843/21117071/2e4176f2-c0b0-11e6-924a-70bfd302e5b1.png)

#####Concatenation was used in order to shift the original signal. 

# **EXP 18**
## Experiment 18 : Multiple Echos
![](https://cloud.githubusercontent.com/assets/2521843/21117068/2e1977ec-c0b0-11e6-961d-626767cc3fb5.png)

#####Pulse Generator was used in order to provide only one FIFO value per cycle instead of using a continuous data_valid, which would result in a huge number of FIFO writes for just one data_in. This is due to the difference between the FIFO's 50MHz and the 10kHz of the data_valid signal.