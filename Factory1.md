### Pre-Oil Layout of Factory
```mermaid
graph LR; 
io[Iron Ore]-->ii[Iron Ingot]
ii-->ip[Iron Plate]
ii-->ir[Iron Rod]
ir-->s[Screws]
io-->si[Steel Ingot]
coal[Coal]-->si
cato[Caterium Ore]-->cati[Caterium Ingot]
ip-->rip[Reinforced Iron Plate]
s-->rip
rip-->mf[Modular Frame]
ir-->mf
copi-->cs[Copper Sheet]
si-->sb[Steel Beam]
si-->sp[Steel Pipe]
sb-->eib[Encased Industrial Beam]
lime[Limestone]-->conc[Concrete]
conc-->eib
copi-->wir[Wire]
wir-->cab[Cable]
cati-->qwir[Quickwire]
qwir-->ail[AI Limiter]
cs-->ail
copo[Copper Ore]-->copi[Copper Ingot]
SAM-->rsam[Reanimated SAM]
rsam-->samf[SAM Fluctuator]
wir-->samf
sp-->samf
ir-->rot[Rotor]
s-->rot
sb-->stat[Stator]
wir-->stat
stat-->mot[Motor]
rot-->mot
Quartz-->qc[Quartz Crystal]
Quartz-->sil[Silica]
```