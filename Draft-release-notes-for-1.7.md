## Draft release notes for 1.7

  - Added facility to read and write the entire grid to FITS file at 4 stages during task execution. (#92)

  - A complete new (fast, flexible) gridding algorithm was added, controlled by a new user parameter par.samplingAlgorithm. (#93)

  - Many knots, traps and tangles in the code have been cleaned out. (#152)

  - Errors in the solution of the RTE corrected. (#153)

  - Line amplitude now calculated using an error function lookup. (#153)

  - Added facility to use the same random seeds for each solution iteration, which allows convergence to be separated from Monte Carlo noise in the calculated level populations. (#187)

  - Grid points labelled non-sink are now labelled as sink points if geometrically they in fact are such. (#188)

  - Photon tracks now keep close to the starting direction rather than diffusing as before. (#190)

  - Sampling of frequencies for spectral lines is now uniform-random across the specified range. (#191)

  - Several minor fixes and additions. (#170, #171, #172, #174, #183, #184, #185, #194, #195, #196)
