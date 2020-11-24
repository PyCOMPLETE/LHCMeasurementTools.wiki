## Preparation
To start:
```bash
cd /afs/cern.ch/work/l/lhcecld/run3_setup
source setup_scrubbing_environment
ipython --pylab
```
For the use of recalculated data make sure that EOS is mounted.



## Analysis and plotting scripts
Scripts are in:
```/afs/cern.ch/work/l/lhcecld/run3_setup/LHC_followup_analysis_scripts```

To plot bunch intensities:
```python
run 003a_plot_fbct_traces.py 6740 --injection
```

To plot the emittances:
```python
run 005_plot_bsrt.py 6740 --highenergy
```

To get losses colorplot:
```python
run 003b_plot_fbct_colormap.py 6740
```

To plot bunch length:
```python
run 004_plot_bunch_lengths.py 6740 --highenergy
```

To plot the stable phase:
```python
run 006_plot_stable_phases.py 6740 --highenergy --obsbox
```
At the moment not working due to bug in pytimber (ticket open).

To plot heat loads vs time for one fill:
```python
# From the logged data (arcs)
run 016_heat_load_arcs_vs_SAMs.py 6740 --var Arcs

# From recalculated data (arcs)
run 016_heat_load_arcs_vs_SAMs.py 6740 --var Arcs --use-recalc --with_press_drop

# From the logged data (special cell)
run 016_heat_load_arcs_vs_SAMs.py 6740 --var special_HC_dipoles

# From recalculated data (special cell)
run 016_heat_load_arcs_vs_SAMs.py 6740 --var special_HC_dipoles --use-recalc --with_press_drop

# To see all the available options:
run 016_heat_load_arcs_vs_SAMs.py --help
```

To plot heat loads over a period:
```python
# To see all the available options:
run 016a_heat_load_period.py --tstart 29-05-2018,00:00 --tend 30-05-2018,12:00 --hourtickspac 6
```

To plot heat loads vs average bunch intensity for one fill:
```python
# To see all the available options:
run 016b_heat_load_vs_intensity.py 6740
```

To plot cell-by-cell heat loads:
```python
run 002b_bar_plot_per_sector_multiple_fills.py 
[ON THE SAME LINE] --at filln:6740!t_h:8.77!t_offs_h:8 filln:6740!t_h:9.5!t_offs_h:8. 
[ON THE SAME LINE] --max-hl-scale 160 --min-hl-scale 0
```
