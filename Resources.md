Below are some resources, organized by branch project, that we can use as the project proceeds.

## Size and Color &mdash;

This is done easily through the `ipyvolume.scatter` method. See the [`ipyvolume` API docs](https://ipyvolume.readthedocs.io/en/latest/api.html).

## Widgets &mdash;

`ipywidgets` is fully implemented, and requires the use of `ipyvolume.pylab` to utilize `matplotlib`'s 3D plotting. You can link widget properties such as in the example [here](http://ipyvolume.readthedocs.io/en/latest/index.html#built-on-ipywidgets).

2018-08-02: I've had success in this branch, but I can't figure out how to export it to HTML. However, work by [chrisjsewell](https://github.com/chrisjsewell) shows that this is indeed possible in his `ipyatom` package (He has HTML examples that work with widgets. See). I can't, however, get his  although I can't get his code to run when I download it and add the other libraries and packages that it requires. I probably should actually follow his install directions, though.

## Meshes, Transparency, REsolution &mdash;

I don't think this is possible with the `ipyvolume.scatter` method. A discussion regarding this between Sewell and and Breddels is available [here](https://github.com/maartenbreddels/ipyvolume/issues/37) and [here](https://github.com/jupyter-widgets/pythreejs/issues/109). Maybe this has been solved? Certainly some of the methods enable transparency, as seen [here](http://ipyvolume.readthedocs.io/en/latest/index.html#quick-intro). We'll probably have to create our own "primitives" and enable transparency and resolution.

Note &mdash; doesn't seem like the control within the scatter plot with `marker="sphere"` has any option to increase the sphere resolution. Again, we may have to create our own primitives to do this.

## Export &mdash;

Ultimately, we want to export this to HTML so that we can embed directly in _Canvas_ or serve the HTML so students can work directly with the fully-integrated problem sets. I can get it to export HTML, but I can't get it to export the associated widgets (see "Widgets" above, Sewell managed to do this &mdash; it is possible).

## Camera Angles &mdash;

We can define an azimuth and elevation using `ipyvolume.pylab.view(azimuth, elevation)`, but this is difficult to control cleanly for crystallographic views. Can we adapt to have crystallographic view instead? There's discussion [here](https://github.com/maartenbreddels/ipyvolume/issues/156).

## Interactivity

Is it possible to have student click on a 3D object and acquire data? Breddels says that, no, we can't do that yet, but that "it will probably". This sent me down a rabbit-hole into [`plot.ly`](https://plot.ly/python/3d-scatter-plots/). It looks possible here (and clearly embedded.) Should we consider it? We should try to reproduce those plots.

## Additional Northwestern Resources: 

Michael Cronin (possible) and Matthew Rich (possible).



