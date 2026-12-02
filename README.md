# Context-Constrained Silent Speech for Face-to-Face Communication
**Author:** yalihongyasheng 
**An engineering design and evaluation protocol for a wearable, user-controlled voice interface**

## Abstract

For people who retain voluntary articulation but cannot reliably produce intelligible audible speech, a wearable sensor could provide an alternative input channel for face-to-face communication. We propose a two-stream system. An environmental microphone transcribes the conversation partner and prepares a short-lived set of candidate replies. A wearable separately records the user's attempted articulation. A local decoder uses that evidence to accept, disambiguate, or reject a candidate before any speech is emitted. The proposed baseline uses multichannel surface electromyography (sEMG) at submental and lateral jaw locations, with a neck deformation sensor evaluated as a standalone comparator and as a complementary channel. The first application is short Mandarin exchanges in settings such as retail counters. The evaluation compares sensor modalities, isolates the contribution of contextual prediction, and measures semantic errors, unintended playback, latency, and robustness after reattachment. This manuscript presents a proposed design and protocol. Prototype performance and clinical benefit remain to be measured.

**Keywords** — silent speech interface, surface electromyography, augmentative and alternative communication, speech physiology, contextual decoding, wearable sensing, Mandarin.

## 1. Research question and scope

Can a wearable distinguish a small set of intentionally articulated responses quickly and reliably enough to improve an everyday conversation compared with selecting a phrase on a phone? The primary hypothesis is that conversational context can reduce the decoding search space and allow speech synthesis to begin before the user completes their turn. A second hypothesis is that sampling multiple articulatory sites improves discrimination over a single throat patch, with a potential trade-off in setup burden.

The initial user group comprises adults who understand the conversational task, can voluntarily attempt articulation, and have limited usable vocal output. The input may include visible mouth movements and residual sound. People with loss of phonation, severe dysarthria, or limitations in voluntary articulatory movement may present different measurable signals. Eligibility and results should therefore be described by functional ability and reported separately by participant group. The interface is a form of augmentative and alternative communication (AAC) [1].

## 2. Biological basis

Speech production combines respiration, phonation, and articulation. Expiratory airflow supplies energy. For voiced sounds, the vocal folds in the larynx oscillate and provide an acoustic source. For many unvoiced consonants, airflow noise at a constriction provides excitation. The vocal tract shapes the resulting sound through the coordinated action of the tongue, jaw, lips, and soft palate [2].

![From silent articulation to speech. The proposed jaw and submental sensor regions provide signals for reply decoding and voice output. Waveforms are illustrative.](figures/silent-articulation.png)

*Figure 1. From silent articulation to speech. The proposed jaw and submental sensor regions provide signals for reply decoding and voice output. Waveforms are illustrative.*

| Structure or muscle group | Role in speech | Relevance to sensing |
| --- | --- | --- |
| Respiratory muscles | Regulate airflow and pressure | Airflow can support residual sound but provides limited evidence for distinguishing individual words. |
| Intrinsic laryngeal muscles | Adjust vocal-fold position and tension | External neck deformation and surface electrodes capture indirect, mixed signals. They cannot isolate intrinsic muscle activity in this design. |
| Extrinsic laryngeal and suprahyoid regions | Contribute to jaw, hyoid, and laryngeal movement | Submental sEMG can record aggregate muscle activity. A neck patch can record associated skin deformation. Swallowing can activate overlapping structures. |
| Jaw and perioral muscles | Coordinate opening, lip closure, and rounding | Lateral jaw or perioral sensing can add evidence unavailable at a single throat site. Placement must be tested with users. |
| Tongue and soft palate | Shape constrictions, resonance, and nasal coupling | External signals reflect some correlated movement. Deep articulatory activity and phonetic contrasts can remain ambiguous. |

Surface EMG measures voltage differences associated with muscle activation through the skin. A deformation sensor measures mechanical changes in the skin or adhesive interface. In a magnetoelastic patch, deformation changes the magnetic flux through a coil and generates an electrical signal [3]. Neither measurement directly identifies a word. The signal-to-language mapping depends on the user's articulation, placement, and the vocabulary under test. In Mandarin, whether silent articulation provides reliably separable evidence for specific tone contrasts is an empirical question. The initial phrase set should avoid relying on tone alone to distinguish opposing meanings.

## 3. Evidence and sensor selection

![Proposed wearable sensing regions. Surface EMG measures muscle electrical activity, while the anterior neck patch measures skin movement.](figures/sensor-comparison.png)

*Figure 2. Proposed wearable sensing regions. Surface EMG measures muscle electrical activity, while the anterior neck patch measures skin movement.*

| Modality | Published evidence | Proposed role |
| --- | --- | --- |
| Single neck deformation patch | Che et al. evaluated five sentences in eight healthy adults and reported 94.68% overall prediction accuracy in that experiment [3, 4]. | Use as the simpler wearable comparator. Test with target users, unseen sessions, and distractor activities. |
| Multichannel face and neck sEMG | Published work demonstrates silent-speech decoding and voicing from sEMG [5, 6]. An open-vocabulary study reported 42.2% word error rate using automatic transcription of synthesized speech in its experimental setup [6]. | Use as the first acquisition platform. Start with submental and lateral jaw sites, then measure the contribution of each channel. |
| sEMG plus piezoelectric deformation | Kang et al. reported a chin-worn system combining electrical and mechanical sensing for silent text input [7]. | Record synchronously and retain both channels only if fusion improves end-to-end performance enough to justify the extra hardware. |
| Active acoustic eyewear | Cornell's EchoSpeech prototype recognized a set of 31 unvoiced commands from articulation-related echoes [8]. | Evaluate as a wearable alternative when continuous electrode contact or reattachment becomes a barrier. |

These studies use different populations, vocabularies, and outcome measures. Their published percentages do not establish a ranking for Mandarin conversational use. A registered pilot for people following laryngectomy provides a relevant line of investigation for face and neck sEMG [9]. It does not establish the performance of the proposed system.

## 4. Proposed architecture

![The partner audio and the wearer’s articulation feed a single playback decision. Unclear attempts result in abstention.](figures/dual-signal-paths.png)

*Figure 3. The partner audio and the wearer’s articulation feed a single playback decision. Unclear attempts result in abstention.*

### 4.1 Context stream

Use streaming automatic speech recognition (ASR) on partner audio. The initial prototype uses a partner-facing microphone or a controlled turn-taking setup so that audio attribution can be tested independently. A constrained generator prepares replies as soon as a turn is interpretable. Each reply carries a turn identifier, a canonical intent, the semantic slots it expresses, a display string, and a playback string. Replace candidates when the question is revised and expire them at the end of the turn or after a short, configurable interval.

Begin with a curated template bank. Then compare it against a language model that selects or phrases candidates under the same schema. Report candidate coverage separately from sensor accuracy. Contextual candidates may be rendered to audio in advance. Preparing an audio buffer confers no permission to play it.

### 4.2 User stream

Synchronize sEMG, deformation, audio, and playback events to a common clock. Record multiple voluntary attempts for each canonical phrase and collect negative examples during listening, swallowing, head movement, and walking. A first signal-processing baseline can combine band-pass filtering, per-channel signal quality checks, and short-window features such as root-mean-square amplitude and waveform length. Compare a regularized linear classifier with a compact temporal model only after the feature baseline is measured. Log electrode layout, acquisition settings, session boundaries, and active channel masks.

Use a calibrated onset detector and an independent intent decoder. The classifier should recognize the voluntary attempt, estimate plausible intents, and allow an unknown outcome. Signal quality checks should catch poor electrode contact, clipping, or missing channels before they reach the playback decision.

### 4.3 Fusion, rejection, and voice output

1. Require evidence of a voluntary articulation event from the wearable.
2. Identify sensor-supported canonical intents and slot values. Reject attempts with inadequate signal quality or confidence.
3. Re-rank only the supported intents using conversational context. Require a minimum separation between the best and a materially different alternative.
4. Play a candidate once for that event. If no candidate is compatible, allow a sensor-only fallback phrase when its confidence is sufficient, or abstain and offer text or manual AAC access.
5. Prevent synthesized audio from opening another reply turn through a playback reference or turn-level echo suppression.

For example, after a partner asks whether the user needs a bag, the generator may prepare “One bag, please” and “No bag, thank you.” If the sensor supports only an affirmative reply, a playback string may say “Yes, please.” An explicit quantity requires supporting evidence or a predefined, user-approved phrase mapping. The language model may improve phrasing within those bounds. Intent polarity, numbers, names, and commitments must remain grounded in the user's signal or explicit selection.

![Example AI workflow. A partner’s question supplies context for cached replies. The wearer’s signal supports a choice before voice output.](figures/ai-reply-workflow.png)

*Figure 4. Example AI workflow. A partner’s question supplies context for cached replies. The wearer’s signal supports a choice before voice output.*

## 5. Prototype and evaluation

### 5.1 Staged implementation

| Stage | Deliverable | Decision |
| --- | --- | --- |
| A. Sensor characterization | Synchronized recording of multiple sEMG channels and one deformation channel during silent articulation and distractor activities. | Identify placements that remain useful after reattachment. |
| B. Offline comparison | Evaluate deformation only, sEMG only, and fusion on identical held-out recordings. | Select the simplest modality that meets the predefined error and coverage goals. |
| C. Live integration | Run the selected decoder with and without contextual candidate preparation. Compare cached and on-demand synthesis. | Establish whether context changes errors, speed, or both. |
| D. User study | Compare the wearable against a familiar phone-based phrase selection workflow in short, counterbalanced conversations. | Measure whether any speed advantage survives setup, calibration, and repair turns. |

Start with a small, speaker-specific inventory such as yes, no, please repeat, please wait, and one or two quantity options that the sensor can distinguish. Test relevant short Mandarin prompts alongside out-of-set replies. Keep the same prompt distribution across sensor conditions. Include deliberately wrong or missing candidates so the evaluation can reveal whether the language model overrides the user. Progress to novel phrases only after performance on the controlled task is understood.

### 5.2 Study design

Use healthy volunteers to check instrumentation and collect nuisance examples, then evaluate target users separately with appropriate consent and ethics review. Collect recordings across different days with full removal and reattachment. Separate training, threshold selection, and testing by session to prevent windows from the same recording leaking across splits. A personalized system should report how much calibration each user needed. Any claim about use without calibration requires a separate participant-held-out analysis.

In the live comparison, counterbalance condition order and use matched task sets to reduce practice effects. Preserve the participant's intended meaning as the reference, capturing corrections and spontaneous replies. Report participant-level results and uncertainty intervals alongside aggregate results. A pilot should estimate variability and inform the sample size for a subsequent confirmatory study.

### 5.3 Outcome measures

| Outcome | Measurement |
| --- | --- |
| Semantic correctness | Count wrong intent, reversed polarity, unsupported slot values, and exact meaning preservation among emitted turns. |
| Unintended playback | Report false emissions per hour of listening and per distractor event. |
| Coverage and repair | Report the share of attempted replies that produce a correct output, plus abstentions, repeats, and manual fallbacks. |
| Latency | Report median and 95th percentile from attempted articulation onset to first audible output. Separately record partner turn completion, decoder commitment, and playback onset. |
| Candidate coverage | Report how often a valid candidate exists before the user's attempt and how often it expires or belongs to the wrong turn. |
| Reattachment and burden | Measure next-day performance, calibration time, comfort, and user preference against the phone baseline. |

Fix thresholds before the held-out evaluation. Report error and coverage together so frequent abstention cannot appear to be a standalone improvement. Replay the same sensor recordings with context enabled and disabled to isolate its effect on decoding. Measure conversational latency live because offline timing alone does not capture user pacing, interaction repair, or device scheduling.

## 6. Privacy, agency, and limitations

Keep live conversation buffers short-lived and prefer local processing. Expose a clear microphone state, a pause control, and a manual communication path. Treat conversation audio, biosignals, and personalized decoder data as sensitive. For reproducibility, release code, configuration, event schemas, and synthetic fixtures. Release participant recordings only where consent and governance explicitly permit it.

The proposed first system is bounded by the user's measurable residual articulation and the tested vocabulary. Speech-motor differences, electrode repositioning, motion artifacts, and background dialogue can reduce reliability. In settings where a wrong utterance has material consequences, provide explicit user confirmation instead of applying the automatic playback rule. A fast demonstration on rehearsed prompts is insufficient to establish sustained communication benefit.

## 7. Conclusion

Conversational prediction can prepare replies while the partner is speaking. Wearable sensing supplies evidence about what the user chooses to say. The first engineering milestone is to show that this combination improves short, real exchanges over phone-based phrase selection while preserving user control. A synchronized comparison of multichannel sEMG, single-site neck deformation, and sensor fusion can determine which hardware is justified before a wearable enclosure is finalized.

## Appendix. Sound wave and particle storyboard

![Four-frame concept storyboard for an explanation of the system. Rendered signals are illustrative.](figures/sound-wave-storyboard.png)

*Figure 5. Four-frame concept storyboard for an explanation of the system. Rendered signals are illustrative.*

## References

1. American Speech-Language-Hearing Association. [Augmentative and Alternative Communication](https://www.asha.org/practice-portal/professional-issues/augmentative-and-alternative-communication/).
2. National Institute on Deafness and Other Communication Disorders. [How Does the Human Body Produce Voice and Speech?](https://www.nidcd.nih.gov/news/multimedia/how-does-human-body-produce-voice-and-speech-text-version).
3. Che, Z., Wan, X., Xu, J., Duan, C., Zheng, T., & Chen, J. (2024). [Speaking without vocal folds using a machine-learning-assisted wearable sensing-actuation system](https://doi.org/10.1038/s41467-024-45915-7). *Nature Communications*.
4. UCLA Newsroom. (2024). [Speaking without vocal cords, thanks to a new AI-assisted wearable device](https://newsroom.ucla.edu/releases/speaking-without-vocal-cords-ucla-engineering-wearable-tech).
5. Gaddy, D., & Klein, D. (2020). [Digital Voicing of Silent Speech](https://aclanthology.org/2020.emnlp-main.445/). *Proceedings of EMNLP*.
6. Gaddy, D., & Klein, D. (2021). [An Improved Model for Voicing Silent Speech](https://aclanthology.org/2021.acl-short.23/). *Proceedings of ACL-IJCNLP*.
7. Kang, J. S., Moon, K. S., Lee, S. Q., Satterlee, N., & Zuo, X. (2025). [A Wearable Silent Text Input System Using EMG and Piezoelectric Sensors](https://doi.org/10.3390/s25082624). *Sensors, 25*(8), 2624.
8. Cornell Chronicle. (2023). [AI-equipped eyeglasses can read silent speech](https://news.cornell.edu/stories/2023/04/ai-equipped-eyeglasses-can-read-silent-speech).
9. ClinicalTrials.gov. [A Pilot Study for a Novel and Personalized Voice Restoration Device for Patients With Laryngectomy](https://clinicaltrials.gov/study/NCT05479643). NCT05479643.
