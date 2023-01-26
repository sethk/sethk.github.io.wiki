If you're profiling UnrealEngine on Windows and your editor won't connect to UnrealInsights, it may be because the port UnrealInsights is trying to use is preallocated by WinNAT. I don't know why WinNAT was running on my system (Docker Desktop maybe?), but it had reserved a huge number of port ranges that looked like this:

```
$ netsh int ipv4 show excludedportrange protocol=tcp

Protocol tcp Port Exclusion Ranges

Start Port    End Port
----------    --------
      1338        1437
      1438        1537
      1538        1637
      1638        1737
      1738        1837
      1938        2037
      2038        2137
      2180        2279
      2280        2379
      2380        2479
      2764        2863
      2932        3031
      3032        3131
      3132        3231
      3232        3331
      3390        3489
      5357        5357
      5426        5426
      5427        5526
      5527        5626
      8884        8884
     50000       50059     *
     54235       54235
     54236       54236

* - Administered port exclusions.
```

If you try to delete these reservations, you'll get a permissions error, even if you're running as Administrator. Try stopping the WinNAT service:
```
nat stop winnat
```
