Date: Fri, 10 Aug 2018 11:29:58 -0400

# Alignment of SplineInterpolator nodes with glTF spline interpolation for X3D 4.0

## Summary

X3D and glTF spline interpolation agree well on the interpolation method
but currently differ on how tangents are derived from input data. There are
two significant differences: X3D uses only one input tangent, whereas glTF
uses two input tangents. And X3D weights tangents in terms of a fraction,
eg. unitless time, whereas glTF weights by the current interval in units of
time, eg seconds. This has implications on the magnitude of the supplied
tangent data, and requires a conversion.

To align X3D with glTF, a new mode field for the spline interpolator nodes
is proposed which can be used for switching processing to a glTF compatible
mode. The mode field's default value (say 'useVelocity') would not lead to
any changes in behaviour. A value of say 'useTangents' would lead to the
following changes in behaviour:

Expect and require a and b type tangents in a keyValue triplet: inTangent
(__a<sub>i</sub>__) value (__p<sub>i</sub>__) outTangent (__b<sub>i</sub>__).
Ignore the keyVelocity field.
Use

  __p__(t) = (2t<sup>3</sup> - 3t<sup>2</sup> + 1)__p0__ + (t<sup>3</sup> - 2t<sup>2</sup> + t)__m0__ + (-2t<sup>3</sup> +
3t<sup>2</sup>)__p1__ + (t<sup>3</sup> - t<sup>2</sup>)__m1__

t is the fractional time in the current interval t<sub>i</sub> to t<sub>i+1</sub>
where the tangents are

__m0__ = (t<sub>i+1</sub> - t<sub>i</sub>)__b<sub>i</sub>__

__m1__ = (t<sub>i+1</sub> - t<sub>i</sub>)__a<sub>i+1</sub>__

As an implementation note, it is important to recognize that time t is not
the fraction_changed relative time used in the key field but the time in
seconds since the start of the current cycle, eg. fraction_changed times
cycleInterval. This is how glTF tangents are defined. It would be also
possible to define t<sub>i</sub> as fractional time (eg. key) and require conversion
of glTF tangents a and b during import by multiplication with the glTF
animation duration (cycleInterval).

It is possible to convert old keyVelocity values to new in and outTangent
values, so over time the default for the mode could become the new
behaviour.

## Detailed discussion

x3d: http://www.web3d.org/documents/specifications/19775-1/V3.3/index.html

gltf: https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#appendix-c-spline-interpolation

fractional time is identical:

s in x3d

t in gltf

velocity/tangent:

__T__ vector in x3d

__m__ vector in gltf, __m__ is input weighted by interval

x3d calculation if velocities are given:
__v__(s) = __S__<sup>T</sup> __H C__

__S__ =

| s<sup>3</sup> | <sub><sub><sup>x</sup></sub></sub>
| --- | -
| s<sup>2</sup> | <sub><sub><sup>x</sup></sub></sub>
| s | <sub><sub><sup>x</sup></sub></sub>
| 1 | <sub><sub><sup>x</sup></sub></sub>

__H__ =

| 2 | -2 | 1 | 1
| --- | --- | --- | -
| -3 | 3 | -2 | -1
| 0 | 0 | 1 | 0
| 1 | 0 | 0 | 0

__C__ =

| v<sub>i</sub> | <sub><sub><sup>x</sup></sub></sub>
| --- | ---
| __v<sub>i+1</sub>__ | <sub><sub><sup>x</sup></sub></sub>
| __T0<sub>i</sub>__ | <sub><sub><sup>x</sup></sub></sub>
| __T1<sub>i+1</sub>__ | <sub><sub><sup>x</sup></sub></sub>

__S__<sup>T</sup> __H C__ =

(2 __v<sub>i</sub>__- 2 __v<sub>i+1</sub>__ + __T0<sub>i</sub>__ + __T1<sub>i+1</sub>__)s<sup>3</sup> +

(-3 __v<sub>i</sub>__ + 3 __v<sub>i+1</sub>__ -2 __T0<sub>i</sub>__ - __T1<sub>i+1</sub>__)s<sup>2</sup> +

(__T0<sub>i</sub>__)s +

__v<sub>i</sub>__ =


__v<sub>i</sub>__(2s<sup>3</sup> - 3s<sup>2</sup> + 1) +

__v<sub>i+1</sub>__(-2s<sup>3</sup> + 3s<sup>2</sup>) +

__T0<sub>i</sub>__(s<sup>3</sup> - 2s<sup>2</sup> + s) +

__T1<sub>i+1</sub>__(s<sup>3</sup> - s<sup>2</sup>)

glTF:

  __p__(t) = (2t<sup>3</sup> - 3t<sup>2</sup> + 1)__p0__ + (t<sup>3</sup> - 2t<sup>2</sup> + t)__m0__ + (-2t<sup>3</sup> +
3t<sup>2</sup>)__p1__ + (t<sup>3</sup> - t<sup>2</sup>)__m1__

The formula's for X3D and glTF are identical if

__p0__ = __v<sub>i</sub>__

__p1__ = __v<sub>i+1</sub>__

__m0__ = __T0<sub>i</sub>__

__m1__ = __T1<sub>i+1</sub>__

So the only difference is how the tangents are derived. 

In glTF they are:

__m0__ = (t<sub>k+1</sub> - t<sub>k</sub>)__b<sub>k</sub>__

__m1__ = (t<sub>k+1</sub> - t<sub>k</sub>)__a<sub>k+1</sub>__

where __a__ and __b__ are provided. __a__ is called the in-tangent and __b__ the
out-tangent.

In x3d the tangents are:

__T0<sub>i</sub>__ = F+<sub>i</sub> __T<sub>i</sub>__

__T1<sub>i</sub>__ = F-<sub>i</sub> __T<sub>i</sub>__

F-<sub>i</sub>  = 2 (t<sub>i+1</sub> - t<sub>i</sub>) / (t<sub>i+1</sub> - t<sub>i-1</sub>)

F+<sub>i</sub> = 2 (t<sub>i</sub> - t<sub>i-1</sub>) / (t<sub>i+1</sub> - t<sub>i-1</sub>)

if the keyVelocities __T<sub>i</sub>__ are provided. So here they are also weighted by
time intervals but in a different way. There are two significant
differences: Only one input tangent is used, __T<sub>i</sub>__, whereas glTF uses two
input tangents. And weight is in terms of a fraction, eg. unitless time,
whereas glTF uses the current interval in units of time, eg seconds. This
has implications on the magnitude of the supplied tangent data.

Is it possible to keep the x3d definition of a tangent and align with glTF
by treating the keyVelocity field as in-tangent and adding a keyVelocityOut
field as out-tangent ?

If the keyVelocityOut field is empty, no changes in behaviour.

If the keyVelocityOut field is populated, use its values __Tout<sub>i</sub>__ in

__T0<sub>i</sub>__ = F+<sub>i</sub> __Tout<sub>i</sub>__

instead of

__T0<sub>i</sub>__ = F+<sub>i</sub> __T<sub>i</sub>__


How to convert the glTF tangent data to x3d tangent data ?

__m1__ = __T1<sub>i</sub>__

(t<sub>i+1</sub> - t<sub>i</sub>)__a<sub>i</sub>__ =  2 __T<sub>i</sub>__  (t<sub>i+1</sub> - t<sub>i</sub>) / (t<sub>i+1</sub> - t<sub>i-1</sub>)

__T<sub>i</sub>__ = __a<sub>i</sub>__ (t<sub>i+1</sub> - t<sub>i-1</sub>) / 2 ; conversion during loading of glTF

__T<sub>i</sub>__: keyVelocity derived from

__a<sub>i</sub>__: in-tangent glTF data

t<sub>i</sub> absolute time; fraction_changed * duration (!);

__Tout<sub>i</sub>__ : keyVelocityOut field

__m0__ = __T0<sub>i</sub>__

(t<sub>i+1</sub> - t<sub>i</sub>)__b<sub>i</sub>__ =  2 __Tout<sub>i</sub>__  (t<sub>i</sub> - t<sub>i-1</sub>) / (t<sub>i+1</sub> - t<sub>i-1</sub>)

__Tout<sub>i</sub>__ =  (t<sub>i+1</sub> - t<sub>i</sub>)__b<sub>i</sub>__ (t<sub>i+1</sub> - t<sub>i-1</sub>)/2(t<sub>i</sub> - t<sub>i-1</sub>);
conversion during loading of glTF

So, yes, this would be possible for maximum backward compatibility.

Alternatively, propose a new mode='useTangents' field for the
SplineInterpolators which switches processing to directly expect the __a__ and
__b__ type tangents in a keyValue triplet: inTangent (__a<sub>i</sub>__) value (__v<sub>i</sub>__)
outTangent (__b<sub>i</sub>__). Variants of this alternative include new nodes
(Spline2PositionInterpolator ..) or a mode field for the regular
Interpolators (PositionInterpolator mode='spline').

Using above relationships, if desired old x3d keyVelocity type tangents
could be converted as:

__m0__ = __T0<sub>i</sub>__

(t<sub>i+1</sub> - t<sub>i</sub>)__b<sub>i</sub>__ =  2 __T<sub>i</sub>__  (t<sub>i</sub> - t<sub>i-1</sub>) / (t<sub>i+1</sub> - t<sub>i-1</sub>)

__b<sub>i</sub>__ =  2 __T<sub>i</sub>__  (t<sub>i</sub> - t<sub>i-1</sub>) / [(t<sub>i+1</sub> - t<sub>i-1</sub>) (t<sub>i+1</sub> - t<sub>i</sub>)]

and

__T<sub>i</sub>__ = __a<sub>i</sub>__ (t<sub>i+1</sub> - t<sub>i-1</sub>) / 2

__a<sub>i</sub>__ = 2 __T<sub>i</sub>__ / (t<sub>i+1</sub> - t<sub>i-1</sub>)

Similar relationships could be found for the case where keyVelocity was not
provided, following the spec procedures.

For mode='useTangents' the keyVelocity field would be ignored.

inTangent and outTangents are required. This has two advantages. It makes
implementation simple and unambiguous. And it provides maximum flexibility
on exactly what kind of cubic spline is achieved since they differ only
(mostly?) in the tangent calculation. Since the tangents almost necessarily
come from a editor tool, the tool will already have calculated these
tangents for export.

x3dom currently uses the regular Interpolator plus mode field variant for glTF purposes.


