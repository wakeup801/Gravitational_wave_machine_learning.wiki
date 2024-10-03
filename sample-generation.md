## ggwd

local: python 3.11

modification: 

* ggwd/config_files/waveform_params.ini: [variable_params]/[static_params]

* ggwd/utils/samplegeneration.py: raw213: iteritems -> items

* ggwd/plot_sample.py: raw37: 0 -> 1

* ggwd/utils/samplefiles.py: raw143/150: value.decode('ascii') -> value.encode('ascii').decode('ascii')

* ggwd/utils/samplefiles.py: raw290/303/320/346: .append -> _.append