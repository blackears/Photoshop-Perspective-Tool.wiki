<h1>Perspective Grids in Photoshop</h1>
<p>&nbsp;</p>
<p>I've been studying perspective lately and wanted to try applying what I was learning in Photoshop. Perspective drawing is much easier when you have perspective grids to reference, so I wrote <a href="Perspective Grids.jsx">this Javascript utility</a> to automatically lay out perspective grids for you.</p>
<p>The tool has several pages, each of which creates a different type of perspective grid. The created grids are stored as paths. To use them, use the path editing tools to move the grids into the position you want and then stroke the paths to draw the grids onto layers.</p>
<h2>&nbsp;</h2>

<h2>Installing</h2>

<p>This tool is being hosted on Github now.  Go there and download the latest release.</p>

<p><a href="https://github.com/blackears/Photoshop-Perspective-Tool/releases" target="_blank">Go to Photoshop Perspective Tools on Github</a></p>

<p>Download this file and unzip it.  Then copy the file 'Perspective Grids.jsx' it into your &lt;Abobe Photoshop&gt;/Presets/Scripts directory, then restart Photoshop. You can then run the script by selecting Files/Scripts/Perspective Grids.</p>
<p>&nbsp;</p>


<h2>Vanishing Point</h2>
<p>Creates a path that shows a vanishing point with many spokes radiating from it. Can create multiple rings around the vanishing point, with each subsequent ring doubling the number of perspective lines.</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/dlgVp.png" width="494" height="280" /></p>
<p>Num Spokes: Number of spokes in the inner ring.</p>
<p>Num Rings: Number of rings about vanishing point.</p>
<p>Inner Radius: Radius of the center ring.</p>
<p>Angle: Rotation applied to path</p>
<p>&nbsp;</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/pathVp.png" width="584" height="482" /></p>
<p>&nbsp;</p>


<h2>Parallel Lines</h2>
<p>A set of evenly spaced parallel lines used in one-point perspective.</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/dlgParallelLines.png" width="494" height="280" /></p>
<p>Num Lines: Number of lines to draw</p>
<p>Span: Breadth in pixles that lines are spread across</p>
<p>Line Length: Length of each line</p>
<p>Angle: Rotation applied to path</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/pathParallelLines.png" width="452" height="400" /></p>
<p>&nbsp;</p>


<h2>Persp Parallel Lines</h2>
<p>Parallel lines with diminishing spacing. Used in one point perspective where objects shrink into the distance. Each line indicates one step further into the distance.</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/dlgPerspParallelLines.png" width="494" height="280" /></p>
<p>Num Lines: Number of lines to draw. Lines are drawn starting with the outside of the span and stepping toward the horizon. Since there are an infinite possible number on lines and since they get bunched together so densly after a while, only the first few lines are drawn.</p>
<p>Span: Distance to cover with lines.</p>
<p>Zoom: Spacing between lines. Larger zoom values produce more evenly spaced lines, much like what you'd see if looking through a telephoto lens.</p>
<p>Line Length: Length of lines drawn.</p>
<p>Angle: Rotation applied to path</p>
<p>&nbsp;</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/pathPerspParallelLines.png" width="452" height="400" /></p>
<p>&nbsp;</p>


<h2>Ellipses</h2>
<p>An ellipse based grid used used for 4-point, multi point and other types of curved perspective.</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/dlgEllipse.png"/></p>
<p>Num Lines: Number of lines between the horizon and top.</p>
<p>Length: Length of horizon line.</p>
<p>Height: Height of apogee of outermost line.</p>
<p>Angle: Rotation applied to path</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/pathEllipse.png" width="452" height="400" /></p>
<p>&nbsp;</p>


<h2>Parabolas</h2>
<p>Parabolas used for the depth component of four point perspective.</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/dlgParabola.png" width="494" height="280" /></p>
<p>Num lines: Number of parabolas above the horizon line.</p>
<p>Radius: Radius of circle parabolas are inscribed in.</p>
<p>Angle: Rotation applied to path</p>
<p><img src="https://github.com/blackears/Photoshop-Perspective-Tool/blob/master/doc/wiki/pathParabola.png" width="452" height="400" /></p>
<p>&nbsp;</p>


<h2>Demonstrations</h2>
<p>One point perspective:</p>

<p><iframe width="420" height="315" src="http://www.youtube.com/embed/tTAqFwki52w" frameborder="0" allowfullscreen></iframe></p>

<p>Two point perspective:</p>
<p><iframe width="420" height="315" src="http://www.youtube.com/embed/D0metrUhcmU" frameborder="0" allowfullscreen>
  <p>&nbsp;</p>
  <p>&nbsp;</p>
  </iframe></p>

<p>Fisheye (Four point) perspective:</p>

<p><iframe width="420" height="315" src="http://www.youtube.com/embed/PrEBnQBTggI" frameborder="0" allowfullscreen></iframe></p>

<p>&nbsp;</p>
<p>&nbsp;</p>

			<hr/>
			Return to <a href="http://www.kitfox.com">www.kitfox.com</a>
