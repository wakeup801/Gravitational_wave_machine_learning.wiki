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