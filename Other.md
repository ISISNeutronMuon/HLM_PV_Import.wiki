### Manual Tests
[hlm_manual_system_tests_v1.0.0.xlsx](https://github.com/ISISNeutronMuon/HLM_PV_Import/files/6075294/hlm_manual_system_tests_v1.0.0.xlsx) (some tests may be outdated after the [#6013](https://github.com/ISISComputingGroup/IBEX/issues/6013) rework)


### Troubleshooting

#### Remove the 127. address from EPICS CA ADDR LIST (duplicate PVs)
```
2021-01-06 10:50:37,936 35236:34060 caproto.bcast.search WARNING  PV TE:NDAHEMON:HA:HLM:IMPURE_HE_SUPPLY:PRESSURE with cid 15002 found on multiple servers. Accepted address is 130.246.49.117:5064. Also found on 127.0.0.1:5064
Remove the 127. address from EPICS CA ADDR LIST (duplicate PVs)
Don't run two IOCs talking at the same FINS PLC (Session IDs).
PLC replies back to the wrong IOC.
Solved by leaving only 130.246.51.255 as EPICS_CA_ADDR_LIST in the HLM Manager.
```

