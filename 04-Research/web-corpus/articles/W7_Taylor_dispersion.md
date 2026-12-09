---
type: web-article
project: "PranRakshak"
track: "W7_Wikipedia_Dossiers"
title: "Taylor dispersion"
url: "https://en.wikipedia.org/wiki/Taylor_dispersion"
domain: "en.wikipedia.org"
published: "Physics/Tech"
words: 1447
keywords:
  - "ble"
  - "dispersion"
scraped_at: "2026-12-09T14:59:34+05:30"
---

# Taylor dispersion

- **Source:** `https://en.wikipedia.org/wiki/Taylor_dispersion` · **Words:** `1,447` · **Track:** `W7_Wikipedia_Dossiers`

---

Taylor dispersion or Taylor diffusion or Shear-induced dispersion is an apparent or effective diffusion of some scalar field arising on the large scale due to the presence of a strong, confined, zero-mean shear flow on the small scale. Essentially, the shear acts to smear out the concentration distribution in the direction of the flow, enhancing the rate at which it spreads in that direction. The effect is named after the British fluid dynamicist G. I. Taylor, who described the shear-induced dispersion for large Peclet numbers. The analysis was later generalized by Rutherford Aris for arbitrary values of the Peclet number, and hence the process is sometimes also referred to as Taylor-Aris dispersion. 
The canonical example is that of a simple diffusing species in uniform Poiseuille flow through a uniform circular pipe with no-flux boundary conditions, but is relevant in many other contexts, including the spread of pollutants in rivers and of drugs in blood flow and rivulet flow.


== Description ==
We use z as an axial coordinate and r as the radial coordinate, and assume axisymmetry. The pipe has radius a, and
the fluid velocity is:

𝒖=w𝒛̂=w0(1−r2/a2)𝒛̂
The concentration of the diffusing species is denoted c and its
diffusivity is D. The concentration is assumed to be governed by
the linear advection–diffusion equation:

∂c∂t+𝒘⋅𝜵c=D∇2c
The concentration and velocity are written as the sum of a cross-sectional average (indicated by an overbar) and a deviation (indicated by a prime), thus:

w(r)=w¯+w′(r)
c(r,z)=c¯(z)+c′(r,z)
Under some assumptions (see below), it is possible to derive an equation just involving the average quantities:

∂c¯∂t+w¯∂c¯∂z=D(1+a2w¯248D2)∂2c¯∂z2
Observe how the effective diffusivity multiplying the derivative on the right hand side is greater than the original value of diffusion coefficient, D. The effective diffusivity is often written as:

Deff=D(1+𝑃𝑒248),
where 𝑃𝑒=aw¯/D is the Péclet number, based on the channel radius a. The interesting result is that for large values of the Péclet number, the effective diffusivity is inversely proportional to the molecular diffusivity. The effect of Taylor dispersion is therefore more pronounced at higher Péclet numbers.
In a frame moving with the mean velocity, i.e., by introducing ξ=z−w¯t, the dispersion process becomes a purely diffusion process,

∂c¯∂t=Deff∂2c¯∂ξ2
with diffusivity given by the effective diffusivity.
The assumption is that c′≪c¯ for given z, which is the case if the length scale in the z direction is long enough to smooth the gradient in the r direction. This can be translated into the requirement that the length scale L in the z direction satisfies:

L≫a2Dw¯=a𝑃𝑒.
Dispersion is also a function of channel geometry. An interesting phenomenon for example is that the dispersion of a flow between two infinite flat plates and a rectangular channel, which is infinitely thin, differs approximately 8.75 times. Here the very small side walls of the rectangular channel have an enormous influence on the dispersion.
While the exact formula will not hold in more general circumstances, the mechanism still applies, and the effect is stronger at higher Péclet numbers. Taylor dispersion is of particular relevance for flows in porous media modelled by Darcy's law.


== Derivation ==
One may derive the Taylor equation using method of averages, first introduced by Aris. The result can also be derived from large-time asymptotics, which is more intuitively clear. In the dimensional coordinate system (x′,r′,θ), consider the fully-developed Poiseuille flow u=2U[1−(r′/a)2] flowing inside a pipe of radius a, where U is the average velocity of the fluid. A species of concentration c with some arbitrary distribution is to be released at somewhere inside the pipe at time t′=0. As long as this initial distribution is compact, for instance the species/solute is not released everywhere with finite concentration level, the species will be convected along the pipe with the mean velocity U. In a frame moving with the mean velocity and scaled with following non-dimensional scales

t=t′a2/D,x=x′−Ut′a,r=r′a,Pe=UaD
where a2/D is the time required for the species to diffuse in the radial direction, D is the diffusion coefficient of the species and Pe is the Peclet number, the governing equations are given by

∂c∂t+Pe(1−2r2)∂c∂x=∂2c∂x2+1r∂∂r(r∂c∂r).
Thus in this moving frame, at times t∼1 (in dimensional variables, t′∼a2/D), the species will diffuse radially. It is clear then that when t≫1 (in dimensional variables, t′≫a2/D), diffusion in the radial direction will make the concentration uniform across the pipe, although however the species is still diffusing in the x direction. Taylor dispersion quantifies this axial diffusion process for large t.
Suppose t∼1/ϵ≫1 (i.e., times large in comparison with the radial diffusion time a2/D), where ϵ≪1 is a small number. Then at these times, the concentration would spread to an axial extent x∼t∼1/ϵ≫1. To quantify large-time behavior, the following rescalings

τ=ϵt,ξ=ϵx
can be introduced. The equation then becomes

ϵ∂c∂τ+ϵPe(1−2r2)∂c∂ξ=ϵ∂2c∂ξ2+1r∂∂r(r∂c∂r).
If pipe walls do not absorb or react with the species, then the boundary condition ∂c/∂r=0 must be satisfied at r=1. Due to symmetry, ∂c/∂r=0 at r=0.
Since ϵ≪1, the solution can be expanded in an asymptotic series, c=c0+ϵc1+ϵc2+⋯ Substituting this series into the governing equation and collecting terms of different orders will lead to series of equations. At leading order, the equation obtained is

1r∂∂r(r∂c0∂r)=0.
Integrating this equation with boundary conditions defined before, one finds c0=c0(ξ,τ). At this order, c0 is still an unknown function. This fact that c0 is independent of r is an expected result since as already said, at times t′≫a2/D, the radial diffusion will dominate first and make the concentration uniform across the pipe.
Terms of order ϵ leads to the equation

1r∂∂r(r∂c1∂r)=Pe(1−2r2)∂c0∂ξ.
Integrating this equation with respect to r using the boundary conditions leads to

c1(ξ,r,τ)=c1a(ξ,τ)+Pe8(2r2−r4)∂c0∂ξ
where c1a is the value of c1 at r=0, an unknown function at this order.
Terms of order ϵ leads to the equation

1r∂∂r(r∂c2∂r)=Pe(1−2r2)∂c1∂ξ+∂c0∂τ−∂2c0∂ξ2.
This equation can also be integrated with respect to r, but what is required is the solvability condition of the above equation. The solvability condition is obtained by multiplying the above equation by 2rdr and integrating the whole equation from r=0 to r=1. This is also the same as averaging the above equation over the radial direction. Using the boundary conditions and results obtained in the previous two orders, the solvability condition leads to

∂c0∂τ=(1+Pe248)∂2c0∂ξ2⇒∂c0∂t=(1+Pe248)∂2c0∂x2.
This is the required diffusion equation. Going back to the laboratory frame and dimensional variables, the equation becomes

∂c0∂t′+U∂c0∂x′=D(1+U2a248D2)∂2c0∂x'2.
By the way in which this equation is derived, it can be seen that this is valid for t′≫a2/D in which c0 changes significantly over a length scale x′≫a (or more precisely on a scale x∼Dt′). At the same time scale t′≫a2/D, at any small length scale about some location that moves with the mean flow, say x′−Ut′=xs′−Ut′, i.e., on the length scale x′−xs′∼a, the concentration is no longer independent of r, but is given by c=c0+ϵc1.


=== Higher order asymptotics ===
Integrating the equations obtained at the second order, we find

c2(ξ,τ)=c2a(ξ,τ)+Pe4(r2−r42)∂c1a∂ξ+Pe232(r26+r42−5r68+r88)∂2c0∂ξ2
where c2a(ξ,τ) is an unknown at this order.
Now collecting terms of order ϵϵ, we find

1r∂∂r(r∂c3∂r)=Pe(1−2r2)∂c2∂ξ+∂c1∂τ−∂2c1∂ξ2.
The solvability condition of the above equation yields the governing equation for c1a(ξ,τ) as follows

∂c1a∂τ−(1+Pe248)∂2c1a∂ξ2=−Pe32880∂3c0∂ξ3.


== Generalization to other flows ==
The shear dispersion for oscillatory flows was studied by E. J. Watson and L. B. Progozhin. The concept of shear dispersion accounting for the effect of variable fluid properties such as density, viscosity and diffusivity is generalized recently. The concept of shear dispersion can be generalised to spatio-temporal periodic flows. Extension to Ostroumov flows is due to M. Emin Erdogan and Phillip C. Chatwin.


== See also ==
Erdogan–Chatwin equation


== References ==


== Other sources ==
Aris, R. (1956). "On the dispersion of a solute in a fluid flowing through a tube". Proceedings of the Royal Society of London, Series A. 235 (1200): 67–77. Bibcode:1956RSPSA.235...67A. doi:10.1098/rspa.1956.0065. S2CID 95229777.
Frankel, I.; Brenner, H. (1989). "On the foundations of generalized Taylor dispersion theory". Journal of Fluid Mechanics. 204: 97. Bibcode:1989JFM...204...97F. doi:10.1017/S0022112089001679. S2CID 123719494.
Taylor, Geoffrey (1953). "Dispersion of soluble matter in solvent flowing slowly through a tube". Proceedings of the Royal Society of London, Series A. 219 (1137): 186–203. Bibcode:1953RSPSA.219..186T. doi:10.1098/rspa.1953.0139. S2CID 97372019.
Taylor, Geoffrey (1954). "The dispersion of matter in turbulent flow through a pipe". Proceedings of the Royal Society of London, Series A. 223 (1155): 446–468. Bibcode:1954RSPSA.223..446T. doi:10.1098/rspa.1954.0130. S2CID 96182418.
Taylor, Geoffrey (1954). "Conditions under which dispersion of a solute in a stream of solvent can be used to measure molecular diffusion". Proceedings of the Royal Society of London, Series A. 225 (1163): 473–477. Bibcode:1954RSPSA.225..473T. doi:10.1098/rspa.1954.0216. S2CID 97701431.
Brenner, H. (1980). "Dispersion resulting from flow through spatially periodic porous media". Philosophical Transactions of the Royal Society of London, Series A. 297 (1430): 81–133. Bibcode:1980RSPTA.297...81B. doi:10.1098/rsta.1980.0205. S2CID 121853893.
Mestel. J. Taylor dispersion — shear augmented diffusion, Lecture Handout for Course M4A33, Imperial College.

---

## Curated Reference Links (External)

- http://www.ma.ic.ac.uk/~ajm8/M4A33/taylor.pdf
- http://www.kirbyresearch.com/textbook
- https://doi.org/10.1098%2Frspa.1956.0065
- https://doi.org/10.1017%2FS0022112089001679
- https://doi.org/10.1098%2Frspa.1953.0139
- https://doi.org/10.1098%2Frspa.1954.0130
- https://doi.org/10.1098%2Frspa.1954.0216
- https://doi.org/10.1098%2Frsta.1980.0205
- https://doi.org/10.1017%2Fjfm.2020.478
- https://api.semanticscholar.org/CorpusID:95229777
- https://api.semanticscholar.org/CorpusID:123719494
- https://api.semanticscholar.org/CorpusID:97372019
- https://api.semanticscholar.org/CorpusID:96182418
- https://api.semanticscholar.org/CorpusID:97701431
- https://api.semanticscholar.org/CorpusID:121853893
- https://doi.org/10.1080%2F13647830.2020.1813335
- https://api.semanticscholar.org/CorpusID:225262971
- https://hdl.handle.net/11343%2F274191
- https://link.springer.com/book/10.1007/978-3-319-23042-9
- https://doi.org/10.1098%2Frspa.2017.0524
- https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5719634
- https://web.archive.org/web/20190428234717/http://www.kirbyresearch.com/textbook/
- https://doi.org/10.1007%2F978-3-319-23042-9
- https://pubmed.ncbi.nlm.nih.gov/29225503
- https://scixplorer.org/abs/2017RSPSA.47370524A
