.. _configuration-files:

Configuration files
===================

``/config_files``, which resides in the same directory as the
``generate_samples.py`` script.

    .. note::
   As briefly mentioned in the introduction, the scripts in this repository
   were written primarily with the goal of using the generated samples for 
   a machine learning application.
   Most of the default values were chosen with this in mind, and for some
   options, we have added additional comments to this documentation about 
   what we think is "good to know" when using this code to create training / 
   testing data for machine learning experiments.

JSON files
----------

``random_seed``
  The seed for the random number generator, which ensures (or at least 
  improves) the reproducibility of the results.
  For example, if you want to generate a training and a test data set for your 
  application, it might make sense to have two `*.json` files that use 
  different random seeds.

Variable Arguments
~~~~~~~~~~~~~~~~~~

More information about *Hardware Injections* can be found `on this website
  <https://www.gw-openscience.org/o1_inj>`_.

* ``[variable_args]``: Here you have to declare the names of the parameters 
  whose values will vary between samples. 
  This is mostly the "physics" of the process, that is, the parameters of the 
  coalescence such as the masses of the compact objects, or the position in 
  the sky. 
  The values for these parameters will be randomly sampled from a probability 
  distribution (see below) for every waveform that is simulated.

``mass1`` and ``mass2``
  The masses of the compact objects in the simulated binary coalescence. 
  The values are given in solar masses, and are per default sampled 
  independently and uniformly at random from the range 
  :math:`[10\ \textrm{M}_\odot, 80\ \textrm{M}_\odot]`.

