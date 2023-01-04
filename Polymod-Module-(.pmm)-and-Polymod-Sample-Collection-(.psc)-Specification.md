## Polymod Module specification
The Polymod module (.pmm) is similar to the Impulse Tracker format. They remain largely compatible, with only a few minor changes.

### Notable changes
* Native stereo support
* Per-sample interpolation settings.
* Enable/disable looping on a sample.
* Ability to load samples from PSC files.

#### Native stereo support
Stereo support in various tracker formats, such as IT and XM, was not officially supported by the original software. Newer players have added support for stereo samples, however to maintain support with older players, the left and right channel are not in the "standard" stereo PCM format.

Stereo support for these formats is typically [L, L, L, L, L, ..... R, R, R, R, R], where the left channel is in one continuous stream, and the right channel is pushed onto the end. While Polymod does support this, mixr does not and therefore it has to be converted to a stereo format mixr expects.

As Polymod is not bound by the lack of stereo support from older players, it takes a more traditional approach of [L, R, L, R, ...]. This is also the format natively supported by mixr, and will make loading faster.

#### Per-sample interpolation settings
Each sample can have its own interpolation setting. This value is a simple boolean value - it is either off, or uses the currently selected interpolation mode.

#### Enable/disable looping in a sample
In most trackers, to create a sample with and without loop points you must duplicate the sample. With Polymod, some unused sound control effect commands, S92 and S93, will allow the user to enable and disable sample looping at any time during the track.

#### Ability to load samples from PSC files
Instead of using samples, a PMM file can load a sample collection file instead. If one is used, samples **cannot** be added to a track individually, and instead all samples must be in the sample collection. See [the information on PSC files](#polymod-sample-collection) for more details.

## Polymod Sample Collection
A Polymod sample collection (.psc) is a collection of samples that can be loaded by any PMM compatible module. These are designed to allow many modules to reuse samples without duplicating the samples, saving space.