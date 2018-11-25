# glTF skins

https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#skins

All skins are stored in the skins array of the asset. Each skin is defined by the inverseBindMatrices property (which points to an accessor with IBM data), used to bring coordinates being skinned into the same space as each joint; and a joints array property that lists the nodes indices used as joints to animate the skin. The order of joints is defined in the skin.joints array and it must match the order of inverseBindMatrices data. The skeleton property points to the node that is the root of a joints hierarchy.

    Implementation Note: The matrix defining how to pose the skin's geometry for use with the joints
    ("Bind Shape Matrix") should be premultiplied to mesh data or to Inverse Bind Matrices.

    Implementation Note: Client implementations should apply only the transform of the skeleton root node
    to the skinned mesh while ignoring the transform of the skinned mesh node. In the example below, the
    translation of node_0 and the scale of node_1 are applied while the translation of node_3 and rotation
    of node_4 are ignored.

## Skinned Mesh Attributes

The mesh for a skin is defined with vertex attributes that are used in skinning calculations in the vertex shader. The JOINTS_0 attribute data contains the indices of the joints from corresponding joints array that should affect the vertex. The WEIGHTS_0 attribute data defines the weights indicating how strongly the joint should influence the vertex.

### From Overview (rephrased)

The skin refers to the InverseBindMatrices. This is an accessor which contains one matrix per joint node. Each matrix transforms the mesh into the local space of the joint.

The globalJointTransform is the transform of the joint to world space.

The jointMatrix transforms a mesh vertex to world space and is:

    jointMatrix[j] = inverse(globalTransform) * globalJointTransform[j] * inverseBindMatrix[j]

The globalTransform is transform surrounding the skinned mesh node needs to be ignored per spec. and so is cancelled out.

### skinned mesh node transform discussion

https://github.com/KhronosGroup/glTF/pull/1195

Strangely, the parent transform of skinned mesh nodes are ignored. But, the transform of the 'skeleton' root node is applied. I believe the reason is that the globalJointTransforms already are global.

https://github.com/KhronosGroup/glTF/issues/1270 is about how to ignore the skeleton key.