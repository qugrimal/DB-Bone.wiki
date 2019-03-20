This page compiles the modalities defined in DB-Bone

The number is the access number to the modality in SQL queries. The first text field is the name of the modality. The next text field contains all the data/measurement type associated to the modality. 

* 1,'nanoCT'
* 2-'muCT', 'BMD,TV,PoV,PoS,PoPf,SMI,PoD,PoDmSD,PoN,PoSp,PoSpSD,Conn,PoSVratio,PoSD,TS,Por'
* 3-'pQCT', 'vBMD,Ct.Th,,'
* 4-'RUS','RUS:rho,RUS:C11,RUS:C22,RUS:C33,RUS:C12,RUS:C13,RUS:C23,RUS:C44,RUS:C55,RUS:C66'
* 5-'BDAT', 'Ct.Pi,Ct.Th,vFAS,vA0'
* 6-'toughness' 'M6:Kel_stat,M6:Kel_dyn,M6:Kjc_stat,M6:Kjc_dyn,M6:Jpl_stat,M6:Jpl_dyn,M6:Jprocess_stat,M6:Jprocess_dyn,M6:Jpropagation_stat,M6:Jpropagation_dyn'
* 7-'CijTOF' 'M7:C11,M7:C22,M7:C33,M7:C44,M7:C55,M7:C66,M7:rho'
* 8-'SAM', 'Z,Por,Z_1,Z_2,Z_3,Z_4,Z_5,Z_6,Ct.Po_1,Ct.Po_2,Ct.Po_3,Ct.Po_4,Ct.Po_5,Ct.Po_6'
* 9-'TissueStrength' , 'YieldStrength, MaxStrength'
* 10-'MacroFEStrength', 'STANCE_Fu,STANCE_S,SIDE_Fu,SIDE_S,NOTES'
* 11-'MacroStrength', 'STANCE_Fu,STANCE_S,SIDE_Fu,SIDE_S'
* 12-'Biochemistry', 'HLNL,DHLNL,PYD,DPD,PEN,coll'
* 15-'FTIR', 'Mineralization index,Carbonation,Crystallinity Index,Mineral Maturity,Collagen Maturity,Mineral Maturity Intensity'
* 16-'muRadio', 'DMB (g.cm3),HI (g.cm3),Porosity'
* 18-'muCT Vibrastem', 'muCT Vibra', 'HU.Vol.1,HU.Vol.2,HU.Vol.1.angle,HU.Vol.2.angle,HU.moy.1-2,HU.moy.1-2.angle,Dif.Vol.Tb,Dif.Vol.Tb.angle'),
* 19-'ETOF', 'M19:E,M19:rho'
* 20-'DXA', 'TROCH_AREA,TROCH_BMC,TROCH_BMD,TROCH_TSCORE,INTER_AREA,INTER_BMC,INTER_BMD,INTER_TSCORE,NECK_AREA,NECK_BMC,NECK_BMD,NECK_TSCORE,WARDS_AREA,WARDS_BMC,WARDS_BMD,WARDS_TSCORE,TOT_AREA,TOT_BMC,TOT_BMD,TOT_TSCORE,DIAGNOSIS,NOTES'

Following modalities with ?? are not yet properly defined. 
* ?? 22-'muCT_TACO', 'muCT_TACO', ''),
* 23-'FEYield', 'FEYield', 'Sigma_y'),
* 25-'SOS5MHz', 'densitty,V1,V2,V3,V23,V13,V12,'
* 26-, 'SOS225MHz', 'density,V1,V2,V3,V23,V13,V12'
* ???9-'TissueStrength', 'TissueStre', 'C11,C12,C22,C33'),
* ?? à supprimer 24-'FEYield', 'FEYield', ''),
* ??13-'SAXS', 'C11,C12,C22,C33'
* ??14-'DRX',  'C11,C12,C22,C33'),
* ?? 17-'Nanoindent','C11,C12,C22,C33'),