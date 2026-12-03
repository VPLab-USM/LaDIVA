# LaDIVA (Laryngeal DIVA)

[![DOI](https://img.shields.io/badge/DOI-10.1371%2Fjournal.pcbi.1010159-blue)](https://doi.org/10.1371/journal.pcbi.1010159)

LaDIVA [(Weerathunge et al., 2022)](https://doi.org/10.1371/journal.pcbi.1010159) is a neurocomputational model that combines the DIVA model of speech motor control with an extended body-cover model (ext-BCM) of the vocal folds [(Zañartu et al., 2014)](https://doi.org/10.1121/1.4901714) for laryngeal motor control.

## Installation

1. Download or clone this repository to a local folder (e.g., `localpath/LaDIVA/`).
2. Download the lookup table `BCMlookuptable.mat` (5.6 GB) from [Zenodo](https://zenodo.org/records/24512678).
3. Place the downloaded `.mat` file in the same folder as the source code (e.g., `localpath/LaDIVA/`).

## Running the Simulink model

1. Open the model file `diva.slx` in the target folder (e.g., `localpath/LaDIVA/diva.slx`) and click on the **Production 'input'** module to open the DIVA graphical user interface (GUI).

![Fig_divaSimulink](https://user-images.githubusercontent.com/13642912/138382798-71486928-02d1-4485-9537-185726db9bcf.PNG)
<p align="left"><b>Figure 1. LaDIVA Simulink model.</b></p>

2. Select the **input** and **output** signals to be observed. In the example below, cricothyroid (CT) muscle activation, thyroarytenoid (TA) muscle activation, subglottal pressure, and glottal constriction are plotted as input signals, while vocal fundamental frequency (*f*₀), vocal sound pressure level (SPL), and voicing are plotted as output signals.

![Fig_DivaGUI](https://user-images.githubusercontent.com/13642912/138383548-401f7220-cdfb-4b45-893d-84cbc8fbb25c.PNG)
<p align="left"><b>Figure 2. LaDIVA graphical user interface (GUI).</b></p>

3. Select the target sound to be produced from the drop-down menu at the bottom and click the **Start** button to run a simulation.

## Introducing perturbations to the model

1. Auditory reflexive or adaptive perturbations of vocal *f*₀ can be introduced by opening the **Auditory Perturbation** block in the Simulink model.
2. Select the perturbation type.
3. For **Auditory Reflexive Perturbation**, you can run a single reflexive trial simulation. Set the perturbation magnitude (in cents), duration, and onset as prompted (see Figure 3).

![PitchReflex](https://user-images.githubusercontent.com/13642912/142690571-8db28e69-55a9-40dd-9f47-7879211a7dfa.JPG)
<p align="left"><b>Figure 3. Setting the perturbation magnitude, duration, and onset for pitch reflexive perturbations in the Auditory Perturbation block.</b></p>

4. For **Auditory Adaptive Perturbation**, you can run simulations with multiple trials. Set the maximum perturbation magnitude (in cents) and the number of trials in each phase as prompted (see Figure 4).

*Note: The number of repetitions in `DIVA_GUI` should match the total number of trials.*

![PitchAdapt](https://user-images.githubusercontent.com/13642912/142690802-c8b824c2-d2fc-4b08-ab84-cc05e46192f8.JPG)
<p align="left"><b>Figure 4. Setting the phases of the adaptation paradigm and the maximum perturbation magnitude in the Auditory Perturbation block.</b></p>

## Modifying feedback and feedforward gains

1. In the main Simulink model, select **Articulatory Velocity and Position Map** and click on the gain blocks to modify the feedback and feedforward gains.

![GainControl](https://user-images.githubusercontent.com/13642912/142690174-85eea060-2c5b-49da-8834-c2fb3088da33.JPG)
<p align="left"><b>Figure 5. Articulatory Velocity and Position Map block.</b></p>

2. The following gain parameters are available:

   * **Feedback Gain (overall):** Set to 1 and not modified.

   * **Feedforward Gain (overall):** Set to 1 and not modified.

   * **Auditory Feedback Gain:** Modify to fit auditory reflexive experimental data.

   ![FBgain](https://user-images.githubusercontent.com/13642912/142690287-8a008cd6-c4ac-4512-b8f3-330b64bca77e.JPG)

   * **Somatosensory Feedback Gain:** Set to 0 and not modified.

   ![FBgainsom](https://user-images.githubusercontent.com/13642912/142690309-c609400c-872a-4bd0-94d3-9f197908b06f.JPG)

   * **Feedforward Learning Rate:** Modify to fit auditory adaptive experimental data.

   ![learningrate](https://user-images.githubusercontent.com/13642912/142690324-ab3050e2-80fb-4d36-ab61-af41462dcf98.JPG)
