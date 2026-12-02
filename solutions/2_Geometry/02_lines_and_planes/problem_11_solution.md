### Exercise 11. Plane Containing a Line and a Point

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

**Solution.**

Take $A=(1,0,2)$ and $v=(1,1,-1)$ on the line. Then

$$
\overrightarrow{AP}=(-1,2,-1)
$$

The normal vector is

$$
n=v\times\overrightarrow{AP}=(1,2,3)
$$

The plane equation:

$$
(x-1)+2y+3(z-2)=0
$$

$$
x+2y+3z=7
$$

Check: for $P=(0,2,1)$ we get $0+4+3=7$. For a general point of the line,

$$
(1+t)+2t+3(2-t)=7
$$

holds for every $t$, so the entire line lies in the plane.
