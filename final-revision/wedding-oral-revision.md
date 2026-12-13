# Power System Protection and Stability — oral revision checklist

Original study outline; no lecture slides reproduced. Status: all items untested until independently recalled. The order is weighted toward requested emphasis, not a prediction of the exam paper.

## Wedding mode
Use 10–15 minute sessions, one question at a time. Answer from memory before reading an explanation. Mark each topic only after a correct explanation without prompting: [ ] untested, [~] partial, [x] mastered. Revisit partial answers after two other topics. Derivations may be recited aloud; diagrams may be traced mentally. Reserve arithmetic and timed written practice for desk mode.

## 1. Instrument transformers
- [ ] CT vs VT/PT vs CCVT, burden, polarity, ratio error and phase displacement; ideal errors zero.
- [ ] CT excitation current, magnetization curve, saturation under high fault current and DC offset; secondary open-circuit hazard.
- [ ] CCVT operation and ferroresonance; protection implications.
- [ ] Explain why two CTs with different excitation characteristics give spill current during through-faults.

## 2. Overcurrent and directional protection
- [ ] ANSI 50/51, instantaneous/definite/inverse time; TCC, pickup, current and time grading, coordination margin.
- [ ] Two phase elements plus one residual earth element: IA+IB+IC=3I0; residual pickup depends on grounding and normal unbalance, not a universal 10% rule.
- [ ] ANSI 67/67N; polarizing quantity, maximum torque angle, zero torque line and forward/reverse decisions.
- [ ] Sketch TCCs and identify primary and delayed backup.

## 3. Distance protection
- [ ] Why overcurrent alone may be insufficient; apparent impedance V/I and ANSI 21.
- [ ] Derive simple impedance, reactance and mho relay characteristics from torque/operating equations; sketch all three on R-X plane.
- [ ] Mho inherently directional in its classical form; reactance characteristic less affected by fault resistance but requires directional supervision.
- [ ] Quadrilateral: independently adjustable resistive/reactive reach and directional boundaries; fault resistance coverage.
- [ ] Three-zone stepped coordination, underreach/overreach, infeed/outfeed and parallel-line zero-sequence mutual coupling.
- [ ] Phase loop ZAB=(VA−VB)/(IA−IB); ground loop ZAG=VA/(IA+k0·3I0), k0=(Z0−Z1)/(3Z1), for the standard compensated loop. Derive rather than memorize only.

## 4. Transformer protection
- [ ] 87T primary; 50/51 and 50N/51N backup; severe internal fault instantaneous element where appropriate.
- [ ] Spill Id=|I1−I2| and bias Ib=(|I1|+|I2|)/2 with compensated current references; external fault ideally zero spill; CT error causes nonzero spill.
- [ ] CT 500:1 illustrative 20 kA through-fault gives 40 A each and zero spill; one-sided internal fault gives 40 A spill.
- [ ] Electromechanical percentage differential relay: operating coil No, two restraint coils Nr/2; flux proportional to ampere-turns; idealized torque proportional to flux squared. Torque balance gives Id=k Ib, k=Nr/No under simplifying assumptions. A practical linear pickup intercept is a characteristic approximation, not exact from adding a constant spring torque to squared torques.
- [ ] Draw trip/restraint characteristic. One-sided internal fault gives Id/Ib=2 (200%); not a universal relay slope setting.
- [ ] Magnetizing inrush vs internal fault, voltage zero-crossing energization and residual flux, unidirectional offset, saturation, second-harmonic restraint/blocking. Inrush magnitude is design dependent; course recall range 8–30 times normal current to verify.
- [ ] Interturn/incipient faults, Buchholz alarm/trip for conservator-type oil transformers; ONAN vs OFAF cooling.
- [ ] ANSI 24 overfluxing: Vrms=4.44 f N Φmax, flux proportional to V/f. Overvoltage or underfrequency raises flux, increasing core saturation, magnetizing demand and heating. Explain hysteresis/eddy losses separately; voltage/frequency disturbance is a cause, not a necessary consequence.
- [ ] Y-Y / Δ-Δ nominal phase alignment for matching vector groups; Y-Δ / Δ-Y generally ±30° depending vector group. Traditional compensation: CTs delta on transformer star side, CTs star on delta side; modern digital relays compensate internally. Pilot wire resistance adds CT burden and contributes to mismatch; interposing CT magnitude/phase compensation.
- [ ] S3φ=√3 VLL IL=3 Vphase Iphase. Star IL=Iphase; delta IL=√3 Iphase.
- [ ] Autotransformer copper/cost advantage for close voltage ratios, no galvanic isolation.

## 5. Busbar protection
- [ ] ANSI 87B; rare but severe bus faults; high-impedance or low-impedance biased differential; remote zone 2/3 and OC backup where applicable.
- [ ] 87T transformer, 87G generator, 87M motor, 87N/87RGF neutral/restricted ground fault (manufacturer notation varies); 67 directional OC.
- [ ] Sketch ideal bus differential, internal/external fault, and worst external fault with one CT fully saturated; saturated branch Zs=Rs+RL (RL is the applicable total lead resistance).
- [ ] Stabilizing resistor in series with relay. Neglect relay impedance and CT excitation for simplified stability: Vset≈(If,ext,max/N)Zs; Rstab≥Vset/Ipu; If,ext,max≈NVset/Zs.
- [ ] General equal-CT approximation with n CTs, ratio N and excitation Io per CT: Vset≈[ΣIk/N−(n−1)Io]Zs for the external-fault case; retain course assumptions.
- [ ] Internal sensitivity: If,int,min≈N(Ipu+n Io), with Io evaluated at setting voltage; distinguish number of CTs n from ratio N. Stability ratio=If,ext,max/If,int,min.
- [ ] Explain numerical relay current normalization; exact narrated 1/3 and 2/3 expression remains to be matched to source diagram.

## 6. Circuit breakers and fuses — exam scope check
- [ ] Official course outline lists lectures 23–24: arc formation/extinction, AC current interruption, breaker classification, fuse types and current/time behavior. Not covered in the narration; confirm final scope rather than assume excluded.

## 7. Power system stability
- [ ] Definition: ability to regain an acceptable operating equilibrium following a disturbance without loss of generator synchronism or unacceptable voltage/frequency deviations.
- [ ] Rotor-angle, voltage and frequency stability; small disturbance vs large-disturbance (transient) rotor-angle stability; sudden faults, line switching, generation/load loss.
- [ ] Synchronous generator: salient vs cylindrical rotor, rotor field winding and stator armature winding, air-gap energy transfer, opposing electromagnetic torque.
- [ ] Ta=Tm−Te=J dωm/dt; positive accelerates, negative decelerates, zero means constant speed. ns=120f/p rpm; electrical ωs=2πf, mechanical ωms=4πf/p.
- [ ] θm=ωms t+δm; differentiate twice, then electrical angle δ=(p/2)δm. H=stored rated-speed kinetic energy/MVA base, in seconds.
- [ ] Derive classical swing equation (near synchronous speed, damping neglected): (2H/ωs)d²δ/dt²=Pm−Pe=Pa in per unit. More exact power form includes ωpu on the left.
- [ ] Single-machine infinite bus: fixed voltage magnitude/angle reference and frequency; E' behind Xd', lossless equivalent Xeq; Pe=(E'V/Xeq)sin δ=Pmax sin δ.
- [ ] During fault Pe falls, Pm approximately constant during first swing because turbine/governor response is slower; kinetic energy increases; after clearing Pe>Pm can decelerate rotor.
- [ ] Draw pre-fault, fault-on and post-fault power-angle curves, δ0, δc, δmax, unstable post-fault equilibrium δu. Equal area criterion: integral of (Pm−Pe,fault) equals integral of (Pe,post−Pm) at first turning point. Critical case δmax=δu.
- [ ] Critical clearing angle δcr vs critical clearing time tcr. For Pe,fault=0 and initial synchronous speed: tcr=sqrt[4H(δcr−δ0)/(ωs Pm)], angles in radians. For nonzero fault transfer solve/integrate swing equation.
- [ ] Fault analysis and symmetrical components to obtain fault-on and post-fault transfer reactances.
- [ ] Course-stated voltage/frequency bounds and governor timings: verify exact operating context before quoting as general standards.

## Desk-mode numerical queue
- [ ] CT error and saturation / 50–51 TCC and coordination.
- [ ] Three-zone distance reaches, phase and earth loop impedance, parallel-line overreach/underreach.
- [ ] 20 kA 500:1 external/internal differential; 220/132 kV 100 MVA current matching; 69/110 kV 20 MVA; 11/66 kV 45 MVA Y–Δ with interposing CTs; V/f numerical.
- [ ] Busbar high-impedance design: setting voltage, stabilizing resistance, minimum detectable internal fault, stability ratio.
- [ ] Synchronous speed and swing-equation acceleration; SMIB power-angle curve; equal-area critical angle and time, including changed post-fault network.
- [ ] Source-specific examples to be reconstructed from actual slides/assignments before treating all input values as confirmed.

## Diagram rehearsal
CT equivalent circuit and magnetization curve; TCC; directional torque line; three R-X characteristics and quadrilateral; stepped distance zones; differential CT/coil circuit and bias characteristic; transformer flux and inrush waveform; vector-group CT compensation; busbar saturated CT equivalent; synchronous generator torque sketch; swing equation reference frame; three power-angle curves and equal areas.

## Mastery rule
No check mark for merely recognizing an answer. Correct definition, physical explanation, equation with conditions and sketch/derivation (where applicable) are required. Mark numerical mastery only after independent written calculation. Start with stability definition, then swing equation, equal-area criterion, percentage differential and high-impedance busbar derivations.
