1.07 	The TruQuant (IQQ) protocol 

“IQQ” = 
* Identification:   	Confidence in identifying common and new metabolites
* Quantification: 	Comprehensive correction of analytical and biological variability for all analytes
* Quality Control: Convenient and automated tools for assuring reproducibility within/across studies

The TruQuant measurement system is a total metabolomics workflow designed to meet the following objectives:
* Daily instrument QA/QC.
* No false data. Reports only compounds of biological origin.
* Accurate compound formula ID for MS alone; complete ID with addition of SWATH, or IM.
* Suppression-corrected measurements for significantly better quantitation.
* Reproducibility.  Sample normalization over any period of time. 
* Mass-spec vendor agnostic; specific extensions for inclusion of Sciex SWATH, and Agilent IM.  

While the Basic IROA and Phenotypic IROA protocols are customizable for almost any experimental design and type, the TruQuant protocol is an advanced combination of these two.  The result is a protocol that is highly optimized for Clinical metabolomics or commercial labs where a large number of samples are routinely analyzed, and/or where higher precision in both quantitation and compound identification, and continuous Quality Assurance and Quality Control (QA/QC) is required.
  
TruQuant combines rock solid daily QA/QC and validated compound identification (the Basic IROA protocol), and targeted quantitation of hundreds of reproducibly named compounds on clinical or experimental samples (the Phenotypic protocol).  The basics of the TruQuant protocol are shown in Figure 1-12.  
The TruQuant protocol involves (2) Standards:

1. A **Standard Sample**, referred to as the **Long-Term Reference Sample (LTRS)**; a fully labeled _S. cerevisiae_ yeast cell extract, labeled at 5% and 95% U-13C and mixed 1:1 that contains a broad spectrum of >500 metabolites including amino acids, peptides, vitamins, carbohydrates, and lipids) is used every day to establish the daily performance of all instrumentation, including chromatographic, associated with the analysis. It is a special variant of the “Basic” IROA sample in which all the compounds present have a specific C13 isotopic balance of their C12 and C13 envelopes of 1 to 1.  Because of their 1 to 1 ratio the 5% and 95% C13 envelopes for all compounds are very well balanced and, unlike other Basic IROA peaks, are always symmetrical, see Figure 1-11D;  ClusterFinder can find these peaks with very great accuracy and precision. 

As the name implies the **LTRS** is a long-term reference sample that will always have the same chemical composition.  We have prepared list of the over 1,400 peaks seen in positive mode and 700 peaks seen in negative mode that one should expect to see not only every day, but also in the IROA IS.  The LTRS sample is analyzed with an eye to collecting specific information: 1) information that provides an account of daily instrument performance, and 2) information to get a validated chemical identity for all peaks. 

Since there is no need to have high accuracy quantitation on this sample, this sample may be analyzed with secondary compound characteristics, such as fragmentation (ms/ms) or Ion Mobility (IM), being collected.  The analytical results of the LTRS analysis will, of course, vary according to the chromatographic method, source, and instruments used, but for any lab on any day using the LTRS will provide very complete overview of daily performance. 

2. The Internal Standard (IROA-IS).   The IROA-IS is a “Phenotypic” IROA Internal standard, containing only 95% C13 which is spiked into experimental samples, see Figure 1-11C. The IROA Internal Sample (IROA-IS), as was noted above is chemically identical to the LTRS but has only the 95% envelopes for each compound and thus may be put into any experimental sample where it will become an IROA “Phenotypic” sample, and the basis for a high accuracy quantitative targeted analysis for the compounds contained in the IROA-IS.   Because this sample is being analyzed quantitatively, unlike the LTRS, all the scans are devoted to achieving better peak shape and quantitation. 

The IROA Internal Sample (IROA-IS), as was noted above is chemically identical to the LTRS but has only the 95% envelopes for each compound and thus may be put into any experimental sample where it will become an IROA “Phenotypic” sample, and the basis for a high accuracy quantitative targeted analysis for the compounds contained in the IROA-IS.   Because this sample is being analyzed quantitatively, unlike the LTRS, all the scans are devoted to achieving better peak shape and quantitation. 

As discussed above, the two Standards used in the IROA TruQuant protocol, the LTRS (Figure 1-11 D), and those phenotypic samples containing IROA-IS (Figure 1-11 C) are combined into a single protocol to achieve better results (better quantitation, validated compound identity, and daily QA/QC) than either of the individual samples could individually. 

![image](https://user-images.githubusercontent.com/101926632/163018484-dd92f546-8eda-419f-a2d7-af3ff3815629.png) 
Figure 1-11 The TruQuant measurement system
 
Points to note:
1. The LTRS (Figure 1-11 D) contains 20 ug of the 5% C13 material and 20 ug of the 95% material dissolved in 40 ul.  Therefore, the LTRS IROA spectra look like Figure 1-11 D’.  The dried analytical samples (Figure 1-A) are resolvated in a solution of 40 ul that contain the same 20 ug of only the 95% material (Figure 1-11 B) to yield Phenotypic samples (Figure 1-11 C) with spectra like Figure 1-B & Figure 1- 11 C’, respectively.
2. The LTRS may be analyzed using ms/ms or IM to verify the identity of isobaric compounds. Since IROA peak envelopes survive either IM and SWATH type profiles (Figure 1-11 D1’, D2’ & D3’ are captured from within Clusterfinder), these are preferred modes of analysis. When available ClusterFinder will use this information when assigning identity.  
3. Identities determined in LTRS are transferred for use in a Targeted analysis in the Phenotypic samples.  Since the amount of IS present in the Phenotypic samples is comparable to that in the LTRS, their chromatographic and MS behavior is generally similar, so a targeted analysis based on LTRS will find all of the same standards and their associated natural abundance isotopomers.  To assure similarity, the LTRS injections are, ideally, randomly distributed within the body of the experimental Phenotypic samples.
4. The Phenotypic samples do not require secondary identity verification, so they are analyzed with all primary scans for better quantitative accuracy. 
5. The LTRS is a Standard Reference sample that will always have the same chemical composition.  Daily QA/QC is determined by:
> 5.a	The number of compounds found each day and the strength of their signal is a QA on sensitivity
> 5.b	The retention time for each compound is a QA on the chromatography
> 5.c	The ratio of in-source fragments to parent compounds for a few selected compounds
> 5.d	 The total signal for all compounds is a QA on injection accuracy

The ability to achieve a high-quality quantitation and a high-quality compound identification rests between the use of both Standards, and the ability to subject the same chromatographic analysis to two different ms analyses.  In addition to the greater number of scans afforded each compound in the phenotypic samples, and therefore greater quantitative resolution, the IROA-IS provides other quantitative enhancements.
Since the quantity and concentration of IROA-IS are the same in all samples over any number of days, the actual quantity of any standard compound is always the same in all samples. Despite this, their peak heights will vary according to the amount of ion suppression that each compound in its particular microenvironment is subjected to.  
In Figure 1-12 a serial dilution is injected, therefore the signal (as seen in A) the should be increasing linearly, while in B (representing the constant amount of IROA-IS) the signal should be constant. Both of these deviations from linearity are the result of suppression. 
 
![image](https://user-images.githubusercontent.com/101926632/163019020-cc010e30-3e9b-4cea-8d68-a37260601019.png)
Figure 1-12 The effect of suppression on natural abundance signals, IROA-IS signals, and their ratio at increasing concentrations.

1)	This suppression is generally unaccountable, but as we can see in Figure 1-12 it is often a severe misrepresentation of the actual concentration.  Note however, the linearity of the ratio of the C12 envelope to the C13 envelope (Figure 1-12-C) is highly correlated to the true concentration ratios.  This is not surprising as the C12 isotopomers and the C13 isotopomers are expected to share most of their physical chemical traits including their level of suppression. 
2)	With this understanding it is possible to calculate the percent suppression for every compound and correct the values to (theoretical) unsuppressed levels. 
3)	Once unsuppressed levels have been determined it is possible to apply a MSTUS normalization  and normalize all of the samples to the IROA-IS.
The steps above represent the path to better quantitation, and ClusterFinder will automatically make all of these calculations.  When you, the user, exports your data for statistical analysis the ClusterFinder data export will provide you with the raw data (as seen), the ratio, the suppression-corrected data, and the normalized data. Based on your needs and experimental design you should choose the appropriate dataset.  

Advantages of the IROA® protocols
The IROA technology directly addresses the majority of metabolomic bottlenecks:
•	Variability is removed.  In a typical IROA experiment, the same cell pool is used to create both control and experimental samples.  This removes the biological variability.
•	Removes sample-to-sample variance, fewer samples are required.  The Control and Experimental samples are run as a single composite sample, reducing the number of analytical samples in half and removing all analytical variance.
•	Overcomes suppression.  Identical molecules are labeled with either U-5% 13C or U-95% 13C, experience the same ionization efficiency and suppression during MS analysis.
•	Artifacts and noise are removed resulting in greater clarity and accuracy.  Molecules from each biological system (Experimental and Control) have a unique isotopic signature; all unsigned molecules (artifacts/noise) can be removed from dataset, decreasing the number of “observations” and false discovery rate.   
•	Compound identification of unknowns. Because samples are isotopically-labeled, a molecular formula for each biochemical compound can be calculated using accurate mass and the number of compounds and the compound readily identified.  Quantitative accuracy. The IROA protocol creates a common, central biochemical point of reference (an Internal Standard for every metabolite measured) that is embedded in every sample thereby enabling measurements of samples with quantitative exactness.
•	Amenable to a completely automated solution (via software).  ClusterFinder software removes irrelevant data, identifies and quantitates molecules of interest. 
•	Very broadly applicable. The IROA experimental system can be used to test many stressing agents including chemical, genetic, environmental or any element or combination of elements that induces physiological alteration.
Saves time, effort and related costs. Since there is an internal standard for every compound measured, the number of replicates required for each experiment can be considerably reduced.
•	Suppression correction, and normalization are performed completely within the ClusterFinder processing.

