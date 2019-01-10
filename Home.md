# Integrated 3D Graphics for Materials Science

JD Emery
2018-07-10, 2018-07-18, 2019-01-01 (update for IPyvolume 5.1)

##  Project Description

The purpose of this project is to formulate interactive 3D representations of difficult-to-visualize materials science objects such as crystals, polymers, dislocations, and ternary phase diagrams. We intend for these models to be accessible, rich in instructional efficacy, providing students with interactive views that can assist with 3D visualization and higher-order spatial reasoning. With the perspective of the user, we want a very limited set of controls to avoid confusing nascent materials scientists and engineers and to improve accessibility for the busy student.

1.  In the first phase, we will target simple crystal structures discussed in MAT\_SCI 201 and 301, and provide rotatable structures with various views (hard-sphere packing, sparse views, cut-widget-controlled transparency and atomic size). We will use previously constructed Asymptote.

2.  In the second phase, we want to expand these models to more complex shapes (e.g, beyond primitives) and enable slicing/cutting of volumes. Also allow for data import and presentation of complex 3D datasets (e.g., tessellated surfaces to render ternary phase diagrams).

3.  In the third phase, we want to make this accessible to other individuals. This will be executed through clear documentation during the project, while also keeping in  mind the ultimate intent of this project --- to have other instructors use this software (with minimal assistance) to teach in  their own classes. This means the creation of Jupyter templates for (as-)easy(-as-possible) use.

4.  In phase four: Can we acquire data to further improve the software? How do I know how long, and in what manner, students are interacting with these objects?
    
## `ipyvolume` install via `Jupyter`/`Conda`. 


We will utilize Jupyter to create shareable notebooks with ipyvolume libraries installed and Jupyter extensions activated. We will host files on GitHub.

Note --- Jupyter will not render 3D graphics on Microsoft Edge as of 2019-01-09! I'm not yet sure where the incompatibility lies, but the cell will execute successfully without any rendered graphic.

First, Anaconda download (bundles Jupyter and most relevant libraries:)

### Anaconda

We will install full Anaconda distribution for the local user. This requires about 3 GB of disk space. Follow the directions [here](https://www.anaconda.com/download/) to install Anaconda. I'm using Python 3.7 with through the Anaconda 2018.12 installer. On 2019-01-09 a reinstall was necessary as I got a new solid state hard-drive (very nice). I have not attempted this personally on Mac --- it was validated in 2019-07.

#### Windows

1.  Open the Anaconda Prompt and type `conda list` to get a list of installed packages.

2.  To access the bundled Jupyter notebook, you can either use the Anaconda Prompt, or add Python and Conda to your path. [This link](https://youtu.be/dgjEUcccRwM) shows us how to do that. (what does this mean?)

3.  Type `jupyter notebook` into the Anaconda Prompt. Jupyter should start up in your preferred browser and access your C:\\ <!-- The back slash is the "escape character". You need to use it twice!-->
    directory.
<!---1. Open the Anaconda Prompt and type `conda list` to get a list of installed packages. If "notebook" is installed check if the version is past 5.3 if it is you are done. "Notebook" and "Jupyter notebook" is the same thing.
2. Open Anaconda Navigator, go to environments and search for "notebook" or "Jupyter notebook".
    change the search to Not installed.
(add the picture)
3. Click the black box next to "notebook" to install

    Click "Apply" in the bottom right to install.
4. open Jupyter notebook by typing `jupyter notebook` into the Anaconda Prompt. -->
#### MacOS

1.  Follow the directions
    [here](https://conda.io/docs/user-guide/install/macos.html).

<!---2.  Open **Terminal** from applications and type `conda list` to get a list of installed packages.

3.  To access the bundled Jupyter notebook you **must** add Python to your path.

4.  Type `jupyter notebook` into **Terminal**. Jupyter should start up in your preferred browser and access your C:\
    directory.-->

### ipyvolume

#### Windows/MacOS

1.  `$ conda install -c conda-forge ipyvolume`

2.  Check to make sure the jupyter extensions are enabled.  `jupyter nbextension list`. You should see that the ipyvolume extension is enabled, as well as jupyter-webrtc, jypter-datawidgets, jupter-threejs, and jypter-js-widgets.

Now you can open a Jupyter Notebook and attempt an example from [IPyvolume](http://ipyvolume.readthedocs.io/en/latest/index.html)

## Challenges

-   We will not know this until we get going, but is [`ipyvolume`](https://github.com/maartenbreddels/ipyvolume) the correct choice? It is still pre-release and is probably limited (v0.5.1). It does seem active (lots of discussion as of 2019-01-10), but development of new capabilities on the main branch on GitHub seems slow.

-   We must ensure embed-ability in HTML on *Canvas*. We should check HTML outputs early to make sure they can be ported.
    
## Alternatives

Are we using the right package? Check out [this video](https://www.youtube.com/watch?v=s-g3E3aAgEo) to get the state-of-the-art. Maybe contact these folks? They are at www.opendreamkit.org, contact Vidar Tonaas Fauske (vidar\@simula.no). Seems they have removed a lot of the head-ache inducing problems.

I went with IPyvolume because it is volumetric rendering based on grids and has widgets enabled for control. Non-gridded representations may be a challenge\...

I have not explored these:

-   `yt`: which looks more developed and cleaner. Nice visualization and LaTeX annotation. Mostly astrophysics examples.

-   `VTK`: historied, interactive with Paraview, lots of good, simple examples for primitives. High-level language? They are seemingly developing a lot of their own stuff\...

-   `Myavi`: Beautiful, but generates static HTML.

-   `pythreejs`: Most fundamental package? Generic, and uses already-existing 3D libraries. Has some more custom interactivity. Good for investigating data --- save out states.

-   `CrystalWalk`: Limited only to crystals.

## Things to explore:


### **(some) LaTeX environments for Jupyter Notebook** [tested 2018-07-09, success]

-   [jupyter\_latex\_envs](https://github.com/jfbercher/jupyter_latex_envs)

-   It is *not* a LaTeX compiler, but is a interpreter, converting to html.

-   *Must use* cell environment.

-   Allows for equation numbering, aligning, some typesetting.

-   Enables lists and enumerations.

-   Enables figure environments.

-   Enables citations, labeling, and referencing.

-   Also explore `Load TeX macros`, which should allow my custom functions.

-   4 months since update, 2 years since last version (v1.30). Author *jfbercher* very active in general.
    
### Code Folding

-   Clean up code snippets?

-   Alternatively, use `Collapsible Headers` for problem sets. Need to access to well-constructed CSS file.

-   Alternatively alternatively, there seems to be a extension that allows for foldable solutions in an exercise: `Exercise2`
    
### Export Embedded HTML

-   Like `nbconvert`?

-   I'm a bit nervous about constructing a bunch of stuff in Jupyter but not being able to utilize it in *Canvas*\...

### Pandoc LaTeX &rarr; Markdown Convert

-   Can I quickly move content from LaTeX to Markdown in a Jupyter notebook?

### Bokeh

-   Bokeh is an interactive visualization library --- enables interactivity with data!!

