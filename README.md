# Chanmin Yeo

I am pursuing an MSc of Agriculture in Biological System Engineering at PGIA, University of Peradeniya. I designed and built an ESP32-based weighing lysimeter to study how water moves through a planted pot.

When a sensor or its calibration changes, **which measurements can I still compare?** I document those decisions in my [Lysimeter Research Notes](https://github.com/YEOChanmin/lysimeter-research-notes).

- **My contribution.** My professor set the research direction. I developed the detailed design and implemented the system with AI assistance, reusing the steel frame from an earlier project. [My contributions and research support](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/docs/MY_CONTRIBUTIONS.md)
- **A decision from the field.** A plant platform once reported zero grams when its sensor could not be detected. I trace how I interpreted that record and where calibration took place as I moved from HX711 to ADS1256. [Read the hardware retrospective](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/from-hx711-to-ads1256.md)
- **An analysis you can run.** Use six transcribed readings to calculate how much the plant and drainage readings differed from their reference masses. A second example uses invented data to show how filling gaps with zero changes a mean. [Reference-mass calculation](https://github.com/YEOChanmin/lysimeter-research-notes/tree/main/examples/l2-reference-mass-20260922) · [Missing-data example](https://github.com/YEOChanmin/lysimeter-research-notes/tree/main/examples/valid-zero-missing-invalid)
