Welcome to the gsoc2015 wiki!

###Issues with export script [BrianWriter.java](https://github.com/NeuroML/org.neuroml.export/blob/master/src/main/java/org/neuroml/export/brian/BrianWriter.java)

* Is only able to export the Fitzugh Nagumo example (https://github.com/NeuroML/NeuroML2/blob/master/LEMSexamples/LEMS_NML2_Ex9_FN.xml). 
For all other examples in the LEMS directory in NeuroML2 (https://github.com/NeuroML/NeuroML2/tree/master/LEMSexamples), identifies them as Multi Cell Models ie Network models with multiple cells in a population and hence doesn't export because there is no information about whether Brian supports such models or not.
* Only exports if there is a runnable component or target specified