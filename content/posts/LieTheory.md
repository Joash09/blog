+++
title = "Lie theory"
author = ["Joash Naidoo"]
date = 2024-09-09T00:00:00-00:00
tags = ["mathematics", "group-theory", "manifolds", "symmetry", "Lie-theory", "physics"]
draft = false
math = "True"
+++

Lie theory marries manifolds to group theory. Most introductions to group theory I have come across begin with an explaination of symmetries. I find it more intuitive to first study groups abstract objects namely a set equipped with a group operation. Groups that also share the properties of manifolds imply a smooth group operation and we can use our tools of differential geometry to describe these groups.

<!--more-->

This the fourth writeup in my collection of notes from the lecture series: "Geometric Anatomy of Theoretical Physics" by Frederick Schuller.

{{< youtube mJ8ZDdA10GY >}}


## Introduction to groups and Lie groups {#introduction-to-groups-and-lie-groups}

Beginning with a set \(G\), a group \((G, \bullet)\) is a set equipped with a single operation. Following this definition, you should see groups aren't a completely new field of study. Vector spaces are considered groups whose primary group operation is vector addition.

One example of a group is the general linear group \(GL(n, \R)\). The general linear group is constructed from the set of endomorphisms (linear maps taking a vector from space to another vector in the same space) equipped with the composition of maps operation. The set is restricted to linear maps whose determinant (anti-symmetric area function discussed previously) is non-zero as formally shown below. Take special notice, following this definition we may be tempted to think of the elements of this particular group as simply matrices representing the linear transformations. This link will be established rigorously when discussing representations of a group.

\[ G \coloneqq \Set{ \phi: \R^n \xrightarrow{\sim} \R^n | det(\phi) \not = 0}\]

A subgroup of \(GL(n, \R)\) is the special linear group \(SL(n, \R)\) which adds an additional restriction that the determinant of the transformation is one. Another subgroup of \(GL(n, \R)\) is the orthogonal group \(SO(n, \R)\), which is the set of transformations which also preserve the Euclidean inner product. Subgroups is an important theme in the study of groups and will be explored later.

There is a type of group which is of particular interest to us, namely: A Lie group. A Lie group, is first and foremost a group. A Lie group is also a group which can be represented as a smooth manifold. This may seem odd at first even when considering smooth manifolds are abstract structures (i.e. just a sets equipped with a topology and a smooth atlas). But consider manifolds are useful for representing **continuous** transformations. An example is the continuous rotations group \(SO(3)\) in \(\R^3\) and is represented as solid sphere manifold. Each point will lie on some axis of the sphere, and hence correspond to some angle rotation along that axis. The distance away from that axis represents the angle of rotation. Hence each point on this manifold represents some rotation operation. By considering groups as manifolds, we can also apply the differential geometry tools made available to us.

For example, in differential geometry there is a lot of emphasis on the vector field acting on a manifold. A vector field of a Lie group, for an example \(SO(3)\) (i.e. the rotations in \(\R^3\)), may indicate the velocities of various rotations. Recall, a point on Lie group manifold represents some rotation operation, and the tangent space at a point thus has the interpretation of all the possible velocities of possible curves through that point.


## Left translation operation {#left-translation-operation}

For any (Lie) group, we can define a left translation map \(l_g\)  which fixes an element \(g \in G\) and applies it after any element \(h \in G\). Although the notation is strange, simply keep in mind we are studying the behaviour of this operation which applies \(g\) after any other element in the group. It doesn't matter what \(h\) is in the study of this operator \(l_g\). Also consider the operator \(l_g\) produces a manifold isomorphic to \(G\). We will see later which properties can be pushed forward or pulled back between these two manifolds.

\[ l_g: G \rightarrow G \]
\[ h \mapsto l_g(h) \coloneqq g \cdot h \]


## Push forward and pull back for \(l_g\) {#push-forward-and-pull-back-for-l-g}

Recall, for a given map \(\phi: M \rightarrow N\), we can infer properties between the two manifolds. \(l_g\) is one such map. First we can define a pull back map \(l_{g^{\ast}}\) which, given knowledge of the covectors for points in \(N\), allows us to infer to the covectors at the mapped point in \(M\). We were able to extend this pull-back map, such that the covector field in \(N\) can tell us about the covector field in \(M\). Notice, we can't simply extend the push forward map \(l_{g_{\ast}}\) in the same way. We can't push a vector field acting in \(M\) to \(N\) the same way we can push the vector at a point in \(M\) to \(N\). A vector field can only be pushed to \(N\) if the map \(\phi\) is smooth and diffeo.


## Left-invariant vector fields {#left-invariant-vector-fields}

Given a Lie group \((G, \bullet)\) a vector field \(X\) on \(G\) is **left-invariant** if the vector field remains the same after it is pushed forward by \(l_{g^{\ast}}\).

\[ X = l_{g^{\ast}}X \]

More practically, when thinking of the tangent vectors individually at a point \(h\) or acting on some smooth function \(f \in C^{\infty}(G)\) we can use the definitions below. In both cases, the push forward of tangent vector at a point \(h\), is equivalent to the tangent vector after just applying a transformation \(g\) after \(h\). Note that the set of all left-invariant vector fields on \(G\) is given the symbol \(L(G)\) and naturally \(L(G)\) is a subset of the set of all vector fields \(\Gamma(TG)\).

\[\forall h \in G: l_{g\ast}(X_h) = X_{gh}\]
\[\forall f \in C^{\infty}(G): X(f \circ l_g) = (Xf)\circ l_g\]
\[L(G) \subset \Gamma(TG) \]

As shown in the previous post, a set of vector fields can be made into an algebra by introducing the bilinear **commutator** operation. Similarly we can equip the set of left-invariant vector fields \(L(G)\) with the same **commutator** operation. However, we will label this operation the **adjoint**. Thus the adjoint is simply an operation which measures the commutativity of two vectors (i.e. derivative operators) belonging to a left-invariant vector field. Although the notation may look strange, keep in mind it allows us to study the _general_ behaviour of the operator irrespective of the operands.

\[ad: L \xrightarrow{\sim} L\]
\[ad(h) \coloneqq [h,\cdot] \quad h \in L\]


## Lie algebras {#lie-algebras}

Recall an algebra is a vector space equipped with "product" operation. The vector space in question is the tangent vector space at a point on the Lie group. This vector space \(T_eG\) is equipped with a Lie bracket \(\llbracket \cdot, \cdot \rrbracket\) to become a Lie algebra.
The Lie bracket has the following properties:

1.  Bilinear
2.  Anti-symmetric
    \[ \llbracket x, y \rrbracket = - \llbracket y, x \rrbracket \]
3.  Jacobi identity
    \[ \llbracket x, \llbracket y, z \rrbracket \rrbracket + \llbracket y, \llbracket x, z\rrbracket \rrbracket + \llbracket z, \llbracket x, y \rrbracket \rrbracket = 0 \]

It is important to note that the Lie bracket is different to the "commutator" bracket of vector fields, but we will try to define the Lie bracket in terms of the commutator of vector fields by introducing "representations" of Lie algebra.

Finally a Lie algebra is differentiated from the Lie group by being written in lower case \(\frak{\text{Fraktur}}\) font. For example the Lie group \(SO(3, \R)\) has corresponding Lie algebra \(\frak{so}(3, \R)\).


## Representation of a Lie algebra {#representation-of-a-lie-algebra}

To make working with a group more concrete, we can represent the elements of a group as the linear transformations of a vector space. Formally, a representation \(\rho\) of a Lie algebra is a linear map to the set of endomorphisms for a vector space \(V\) (i.e. maps elements in a vector space into itself) such that the Lie bracket is simply the commutator in the **representation space** \(V\).

\[\rho: L \xrightarrow{\sim} End(V)\]
\[\rho(\llbracket a, b \rrbracket) = [\rho(a),\rho(b)] = a \circ b - b \circ a \]

We saw previously, we can make the set of left invariant vector fields of a Lie group into a algebra by introducing the adjoint operation. Similarly we can extend the representation space \(V\) to be an algebra by equipping the space with a bilinear operation \(\llbracket \cdot, \cdot \rrbracket\) called the Lie bracket. The Lie bracket defined in terms of the adjoint operation which acts on the push forward of vectors in the left-invariant vector fields of the group.

\[ \llbracket a, b \rrbracket = [l_{g^\ast}(a), l_{g^\ast}(b)]\]

The adjoint representation is not the only representation of a Lie algebra. A representation depends on the type vector space and its underlying field. For example the Lie algebra \(\frak{so}(3, \R)\) also has a representation \(\rho: \frak{so}(3, \R) \rightarrow End(\R^3)\) or, more famously, the spin representation \(\frak{so}(3, \R) \rightarrow End(\cnums^2)\).


## Isomorphism between vector fields on Lie groups and vectors in Lie algebra {#isomorphism-between-vector-fields-on-lie-groups-and-vectors-in-lie-algebra}

There is an equivalence between thinking of a vector field or simply thinking about the tangent space at the identity operation of a Lie group.

\[(L(G), [\cdot, \cdot]) \cong (T_eG, \llbracket \cdot, \cdot \rrbracket)\]

One can prove this vector space isomorphism by introducing the following linear map \(j\), and showing \(j\) is linear, left-invariant bijective map. For more tangible calculations \(j\) is referred to as the **exponential** map.

\[j: T_eG \xrightarrow{\sim} L(G)\]
\[A \mapsto j(A) \coloneqq l_{g^\ast}(A) \quad \forall g \in G\]


## Classifying Lie subgroups and subalgebras {#classifying-lie-subgroups-and-subalgebras}

As we will see in the following sections, an important theme in group theory is to study the subgroups (and respective subalgebras) of a Lie group. The goal is be able to decompose a Lie algebra into a "product" of simple Lie algebras and subalgebras.


### Solvable groups and Lie algebras {#solvable-groups-and-lie-algebras}

A subgroup is simply a subset of elements belonging to a group, which can be equipped with the group operation and be made into a group itself (i.e. must contain the identity element and be closed under the group operation). The simplest subgroup for all groups is the trivial subgroup which only contains the identity element. More interesting subgroup classifications include normal subgroups which has the following additional property.

\[H \subset G: x \in H: xHx^{-1} = H\]

From normal subgroups, we can construct another class of subgroups called quotient groups. Quotient groups are constructed from equivalence classes of elements. As discussed previously in topology, fundamental group is a quotient group.

Another important subgroup of a group is the commutator subgroup. The commutator operation of a group is defined as:

\[[g, h] = g^{-1}h^{-1}gh\]

If \(g\) and \(h\) commute, then \([g, h] = e\). The commutator subgroup \(N\) is generated by all the possible commutators for elements in a group \(G\). The quotient group \(G \ N\) is abelian if and only if \(N\) is a commutator subgroup. A group is solvable if by continuously taking the quotient group of the group before with respect to the commutator subgroup you arrive at the identity element \(e\). Naturally if the group is only made up of commutative operations, then the group is trivially solvable.

Recalling the equivalence between Lie groups and Lie algebras, we can extend this notion of solvable groups to Lie algebras. A trivial example of a solvable Lie algebra is an abelian algebra since by definition \([a, b] = 0\).

\[\Set{0} \subseteq \dots \subseteq [[R, R], [R, R]] \subset [R, R] \]


### Ideals of a ring {#ideals-of-a-ring}

Recall a ring is a set equipped with a multiplication operation which does not require an inverse. For any ring, we can construct a subset of the ring \(I \subset R\) preserving the same multiplication operation. This subset is an ideal of the ring. A simple example of a ideal is the set of even numbers in ring of integers \(\Z\). The product of two even numbers will itself be an even number. For any ring there are at least two **trivial** ideals, the identity of the ring (since the product of identity, the only element of this ideal, with itself is the identity) and the ring itself.

Ideals for a ring are analogous to subgroups for a group. I discussed earlier how \(SL(n, \R)\) and \(SO(n, \R)\) are subgroups to the Lie group \(GL(n, \R)\). Following this, we can extend the notion of ideals to Lie algebras. Recall the isomorphism between the Lie group and its algebra. The ideal of a Lie _algebra_ is therefore a sub-vector space (group equipped with a Lie bracket \([\cdot, \cdot]\)) such that \([I, L] \subset I\). Similarly to rings, Lie algebras have the following trivial ideals.

\[ [\Set{0}, L] = \Set{0} \]
\[ [L, L] \subseteq L \]


### Simple Lie groups and Lie algebras {#simple-lie-groups-and-lie-algebras}

A group is simple if it is non-trivial and does _not_ contain any non-trivial ideals (i.e. can't construct any ideals from the group other than the two trivial ideals).


### Levi Decomposition {#levi-decomposition}

Any finite dimensional Lie algebra can be decomposed as follows, where \(R\) is a **solvable** Lie subalgebra and \(L_1, \dots, L_n\) are **simple** Lie algebras.

\[L = R \oplus (L_1 \oplus \dots \oplus L_n)\]


## Killing form of a Lie algebra {#killing-form-of-a-lie-algebra}

The Killing form is a bilinear map which we will equip to a Lie algebra. It is defined abstractly, but the operation acts as a pseudo inner product for semi-simple Lie algebras.


### Inner product space of an algebra {#inner-product-space-of-an-algebra}

Recall a vector space is simply a set equipped with addition and s-multiplication operations. We have yet to describe an operation that will allow us to calculate geometric lengths and angles of vectors. Thus, one can introduce the inner product operation, a bilinear map, which will allow us to do just that. Such a map must have the following properties:

-   Linear (by definition)
-   Positive definiteness
-   Conjugate symmetry (specifically for vector spaces with an underlying \(\cnums\) field)

Interesting examples of inner product spaces for the tangent space of a manifold equipped with an inner product gets the name: **Riemannian manifold**. This manifold is particularly useful in describing general relativity. However, to build up to the Killing form, one must recognize we can weaken the positive definiteness property of the inner product.


### Trace operation {#trace-operation}

On the surface, the trace operation is simply the sum of the diagonal components of square matrix as shown below. But starting abstractly, we can define the trace operations on the set on endomorphisms of a vector space. The set of endomorphisms are of course the set of linear maps from a vector space to itself and as such imply square matrices. The trace operation provides deeper insight since the operation is not dependant on any choice of basis (particularly interesting for physics applications).

The trace of a matrix is an interesting operation which requires us to first consider how it is defined in terms of the matrix components, but then it proves to not rely on a basis and provides deeper insight to the eigenvalues and inner product space for that matrix (i.e. linear transformation). The trace of a matrix is given as:

\[tr: \text{End}(V) \xrightarrow{\sim} K \]
\[tr(A) = \sum^{n}_{i=1} a_{ii}\]

To show the trace operation does not depend on a basis consider two similar matrices \(A\) and \(B\) with different choice of basis. By definition a matrix \(B\) is similar to \(A\) if there exists an invertible matrix \(P\) such that \(B = P^{-1}AP\).

\[tr(B) = tr(P^{-1}AP) = tr(P^{-1}PA) = tr(A)\]

It is also trivial to show \(tr(AB) = tr(BA)\), thus the trace is an operation which is natural to introduce when defining operations that must be symmetric (such as the inner product). It also follows directly since \(tr(AB) = tr(BA)\), then that if the trace of the commutator between \(A\) and \(B\) is zero (i.e. \(tr([A, B]) = 0\)).


### Killing form {#killing-form}

Using the trace operation we can define a bilinear map with properties of an inner product space.

\[K: L \times L \xrightarrow{\sim} \cnums \]
\[ K(a, b) \coloneqq tr(ad(a) \circ ad(b)) \]

Note the Killing form is symmetric \(K(a,b) = K(b,a)\), a property inherited by the trace operation.


## Degenerate and non-degenerate forms {#degenerate-and-non-degenerate-forms}

Recall an algebra is equipped with a bilinear form: \(f: V \times V \xrightarrow{\sim} K\). A non-degenerate form implies if the bilinear map maps to \(0 \in K\), then at least one of the arguments to the map is \(0 \in V\). Formerly:

\[ \forall y \in V: f(x, y) = 0 \implies x = 0\]

This is significant since it implies the bilinear map in _injective_. It follows, if the map does not hold the non-degeneracy property, then the map is degenerate.


### Semisimple Lie algebra {#semisimple-lie-algebra}

Using our definitions of a non-degenerate linear map, there is the following theorem: A Lie algebra is semisimple if and only if the Killing form is non-degenerate. And if the Lie algebra is semisimple, we can think of the Killing form as the pseudo-inner product acting on the Lie algebra.


## Group generators and the Cartan subalgebra {#group-generators-and-the-cartan-subalgebra}


### Generators of a group {#generators-of-a-group}

A generating set of a group, is a subset of the group equipped with the group operation which can generate every element within larger the group. Consider the set of integers equipped with the addition operation to form the group of integers. All integers could be generated from the subset \(\Set{1}\) equipped with addition operation (for which the inverse is \(-1\)).


### Cartan subalgebra {#cartan-subalgebra}

For any finite dimension Lie algebra, there exists a Cartan subalgebra \(H\), which is a generating subalgebra for a Lie algebra \(L\). The Cartan subalgebra has a basis \(h_1, \dots h_m\), which can be extended (generates) the rest of the basis vectors \(e_1, \dots, e_{d-m}\) for the entire Lie algebra. These basis vectors are the eigenvectors for any \(ad(h)\) where \(h \in H\). That is to say the commutator between vector \(h\) in Cartan subalgebra and basis vector \(e_\alpha\) in Lie algebra will simply produce a scaled basis vector \(\lambda_\alpha(h) e_\alpha\).

\[H \subset L\]
\[\underbrace{ad(h)\underbrace{e_\alpha}_{\text{vector (i.e. derivative operator)}}}_{\text{commutator for 2 vectors}} = \underbrace{\lambda_\alpha(h)}_{\in \cnums}e_\alpha\]

Take note \(\lambda\) is a linear map \(H \xrightarrow{\sim} \cnums\), hence belongs to the dual of Cartan subalgebra \(H^\ast\). The set of these linear maps is referred to as the **root set** \(\Phi\).

\[ \Phi \coloneqq \Set{\lambda_1, \dots, \lambda_{d-m}} \subset H^\ast \]

The root set of the Cartan algebra are not linearly independent. The root set _always_ contains a linearly independent subset \(\Pi\) called the fundamental roots which cover the entire span of \(H^{\ast}\) (i.e. we can find a basis for \(H^\ast\)).

\[\Pi \subset \Phi\]
\[span(\pi) = H^{\ast} \quad\text{where } \pi \in \Pi\]
\[\forall \lambda \in \Phi: \exists n_1, \dots, n_f \in \N: \exists \epsilon \in \Set{-1, 1}: \lambda = \epsilon \sum^f_{i=1}n_i\pi_i\]

It is also useful to define the Killing form \(K^\ast\) which acts on elements of the dual of the Cartan subalgebra and maps them to the underlying field, as per the aforementioned definition. This tremendously useful, since as mentioned previously, if the Killing form is positive definite and non-degenerate, then it acts as a pseudo inner product which allows us to calculate the lengths and angles between the fundamental roots (i.e. the linear independent basis vectors of the Cartan subalgebra).

\[K^\ast: H^\ast \times H^\ast \rightarrow \cnums\]
\[K^\ast(\mu, v) \coloneqq K(i^{-1}(\mu), i^{-1}(v)) \quad\text{where}\]
\[i : H \rightarrow H^\ast\]
\[i(h) \coloneqq K(h, \cdot)\]


### Properties of Cartan subalgebra {#properties-of-cartan-subalgebra}

If the Lie algebra is simple, then the Cartan subalgebra \(H\) is abelian (i.e. \([H, H] = 0\))


## Weyl transformation and group {#weyl-transformation-and-group}

Recall the fundamental roots \(\Pi\) of a Cartan subalgebra \(H\) are the set of linearly independent maps to determine the eigenvalues of the remaining basis vectors of the entire Lie algebra \(L\). These linear maps form part of a larger set called the root set \(\Phi\). This section simply looks at how we can reconstruct \(\Phi\) given \(\Pi\). We will require the map \(K^\ast\), which was introduced in the previous section, and under certain conditions, provides us with a notion of calculating lengths and angles between the fundamental roots. To reconstruct \(\Phi\), introduce a linear map \(s_\lambda\) which takes an element in the dual of the Cartan algebra and maps it to another element in the dual of the Cartan algebra. This map is called the Weyl transformation.

\[s_\lambda: H^\ast \rightarrow H^\ast\]
\[s_{\lambda}(\mu) \coloneqq \mu - 2 \frac{K^{\ast}(\lambda, \mu)}{K^\ast(\lambda, \lambda)}\lambda \]

We can construct group \(W\) as the set of Weyl transforms for roots in the root set (i.e. \(\lambda \in \Phi\)) with the composition of maps as the group operator.

\[W \coloneqq \Set{ s_\lambda | \lambda \in \Phi }\]
\[\forall w \in W: \exists \pi_1, \dots, \pi_n \in \Pi: w = s_{\pi_1} \circ \dots \circ s_{\pi_n}\]

Thus we see every root is produced by the action of the Weyl group and it is the "repeated action" of Weyl group generates the root space (i.e. Weyl group merely permutes the roots).

\[\forall \lambda \in \Phi: \exists w \in W, \pi \in \Pi: \lambda = w(\pi)\]
\[\forall w \in W: \forall \lambda \in \Phi: w(\lambda) \in \Phi \]


## Classifications of Lie groups via Dynkin diagrams {#classifications-of-lie-groups-via-dynkin-diagrams}

Steps to draw a Dynkin diagram:

1.  For every fundamental root, draw a circle
2.  For \(\pi_i, \pi_j \in \Pi\), draw \(n_{ij}\) lines between them
3.  For \(n_{ij} \in \Set{2,3}\) use \(<\) or \(>\) sign to relate them

{{< figure src="/ox-hugo/Connected_Dynkin_Diagrams.svg" >}}

From the Dynkin diagram, we can classify two Lie algebra series. The classical series includes \(A_l: l \geq 1\), \(B_l: l \geq 2\), \(C_l\) and \(D_l\). The exceptional series includes \(E_6\), \(E_7\), \(E_8\), \(F_4\) and \(G_2\).
