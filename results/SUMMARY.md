# Summary (full run)

## Surrogate accuracy on the test set

```
        target    R2   MAE
            G1 0.827 0.030
            Gc 0.829 0.025
          F_CZ 0.814 0.045
      blockade 0.766 0.162
          a1sq 0.865 0.044
       Fflip_p 0.998 0.006
pump_in_window 0.895 0.038
```

## Learning curve

```
 n_train    R2
     250 0.492
     500 0.572
    1000 0.709
    2000 0.744
    4000 0.787
    8000 0.823
    8317 0.827
```

## Best gate of each signal shape

```
  signal shape  signal FWHM (ns)  pump FWHM (ns)  delay (ns)    G1   +/-  F_CZ  |a1|^2   F_s  P_exit  blockade  pump occupancy
      exp_rise               5.0            62.5         5.0 0.895 0.003 0.946   0.958 0.976   0.987      24.5           0.890
      triangle              14.1            62.5        -2.5 0.876 0.001 0.910   0.970 0.996   0.992      25.3           0.859
      gaussian              18.4            62.5        -2.5 0.873 0.001 0.908   0.969 0.996   0.992      23.1           0.856
super_gaussian              21.9            62.5        -2.5 0.859 0.001 0.889   0.974 0.997   0.992      26.0           0.870
          sech              16.1            62.5        -2.5 0.855 0.001 0.895   0.964 0.994   0.992      24.3           0.852
```

## Superposed control

```
   G1  coherence  coherence_delay_undone  coherence_delay_and_reversal_undone  pump_absent_arrives_later_ns  pump_present_vs_input  pump_present_phase_over_pi  pump_absent_vs_input  pump_absent_vs_reversed_input  pump_absent_phase_over_pi  branches_vs_each_other_shifted
0.895      0.142                   0.711                                0.958                        14.124                  0.974                        -0.0                 0.507                          0.991                       -1.0                           0.509
0.863      0.195                   0.901                                0.919                        17.584                  0.995                        -0.0                 0.860                          0.866                        1.0                           0.829
0.821      0.500                   0.934                                0.949                        23.441                  0.982                        -0.0                 0.972                          0.972                        1.0                           0.928
0.857      0.692                   0.959                                0.963                        26.832                  0.993                         0.0                 0.993                          0.994                       -1.0                           0.980
```

## Cost of the search

```
                           stage  simulations  core_hours  max_memory_GB
                        test set         1000        0.54           0.70
                training, random         6000        3.33           0.73
        training, active round 1          558        0.16           0.74
        training, active round 2          583        0.17           0.63
        training, active round 3          584        0.20           0.70
        training, active round 4          592        0.18           0.60
                       shortlist          110        0.01           0.06
                exhaustive sweep         2352        0.32           0.07
                fine local sweep         1160        0.07           0.04
              fine sweep re-runs           60        0.20           0.53
                 half-step check          160        0.52           0.53
            error bars, dz = 3.0            5        0.00           0.13
            error bars, dz = 2.0            5        0.01           0.30
                           total        13169        5.71           0.74
exhaustive, whole grid at dz = 6       306735      164.76           0.78
```

## Nonlinear coupling and intrinsic loss

```
sig_shape  upsilon_tau_s           Qi    G1  F_CZ  a1sq  P_exit
 exp_rise          1.003          inf 0.461 0.675 0.863   0.792
 exp_rise          1.505          inf 0.625 0.800 0.890   0.876
 exp_rise          2.006          inf 0.730 0.864 0.916   0.922
 exp_rise          2.508          inf 0.795 0.899 0.932   0.948
 exp_rise          3.010          inf 0.835 0.919 0.943   0.964
 exp_rise          4.013          inf 0.877 0.938 0.954   0.980
 exp_rise          5.016          inf 0.895 0.946 0.958   0.987
 exp_rise          7.524          inf 0.912 0.953 0.962   0.994
 exp_rise         10.032          inf 0.919 0.957 0.964   0.996
 triangle          1.003          inf 0.486 0.744 0.888   0.736
 triangle          1.505          inf 0.739 0.888 0.946   0.881
 triangle          2.006          inf 0.828 0.909 0.968   0.941
 triangle          2.508          inf 0.851 0.910 0.970   0.965
 triangle          3.010          inf 0.860 0.909 0.970   0.976
 triangle          4.013          inf 0.872 0.910 0.970   0.987
 triangle          5.016          inf 0.876 0.910 0.970   0.992
 triangle          7.524          inf 0.879 0.910 0.970   0.996
 triangle         10.032          inf 0.881 0.910 0.970   0.998
 exp_rise          5.016 1.000000e+11 0.893 0.946 0.958   0.985
 exp_rise          5.016 3.000000e+10 0.889 0.946 0.958   0.980
 exp_rise          5.016 1.000000e+10 0.877 0.946 0.958   0.967
 exp_rise          5.016 3.000000e+09 0.835 0.945 0.957   0.923
 exp_rise          5.016 1.000000e+09 0.728 0.939 0.954   0.813
 exp_rise          5.016 5.000000e+08 0.596 0.926 0.943   0.683
 exp_rise          5.016 2.000000e+08 0.333 0.850 0.871   0.450
 exp_rise          5.016 1.000000e+08 0.130 0.654 0.652   0.305
 triangle          5.016 1.000000e+11 0.874 0.910 0.970   0.990
 triangle          5.016 3.000000e+10 0.870 0.910 0.970   0.985
 triangle          5.016 1.000000e+10 0.858 0.910 0.970   0.972
 triangle          5.016 3.000000e+09 0.817 0.908 0.970   0.928
 triangle          5.016 1.000000e+09 0.714 0.902 0.968   0.818
 triangle          5.016 5.000000e+08 0.585 0.886 0.961   0.687
 triangle          5.016 2.000000e+08 0.324 0.790 0.903   0.454
 triangle          5.016 1.000000e+08 0.124 0.561 0.728   0.304
```

## Detuning tolerance

```
    gate mode      unit  drop_0p01  drop_0p05
exp_rise    f   Upsilon      0.445      0.790
exp_rise    p linewidth      0.071      0.164
exp_rise    s linewidth      0.076      0.177
triangle    f   Upsilon      0.667        NaN
triangle    p linewidth      0.067      0.154
triangle    s linewidth      0.075      0.174
```

## Cavity-matched pulses

```
    G1   F_CZ   a1sq  P_exit  pump_in_window
0.8952 0.9464 0.9585  0.9869          0.8904
0.8915 0.9432 0.9577  0.9869          0.8858
0.8849 0.9381 0.9554  0.9873          0.8631
0.8209 0.8935 0.9329  0.9849          0.8177
```

