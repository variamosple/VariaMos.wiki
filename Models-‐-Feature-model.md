# Feature model
A feature model is a compact representation of all the products of the Software Product Line (SPL) in terms of "features". Feature models are visually represented by means of feature diagrams. Feature models are widely used during the whole product line development process and are commonly used as input to produce other assets such as documents, architecture definition, or pieces of code.

A SPL is a family of related programs. When the units of program construction are features—increments in program functionality or development—every program in an SPL is identified by a unique and legal combination of features, and vice versa.

# Feature model elements
## Elements
- **Root feature:** represents the root of the SPL. Commonly, the root feature is named as the SPL name.  
- **Abstract features:** represents features which are not leaf features. These are features that allows to group features in lower levels. 
- **Concrete features:** represents leaf features. 
  - **Selected:** concrete features contains a property called selected, which allows to define if the feature will be selected or not for the current product.
- **Bundle:** is an element that allows to group features with conditions.
  - **BundleType:** represents the bundle type, available options are (i) and, (ii) or, (iii) xor, and (iv) range. These options are explained in the _feature relations_ section.
  - **LowRange:** used when _bundleType_ is _range_. It is used to specific the minimum number of features which can be selected.
  - **HighRange:** used when _bundleType_ is _range_. It is used to specific the maximum number of features which can be selected. Permitted values are numbers or an asterisk (*).

## Constraints
- Only one _root feature_ can be created in each model.

## Cloned elements
- New _concrete_ features are cloned into the [Binding Feature Component model](https://github.com/VariaMosORG/VariaMos/wiki/Models-%E2%80%90-Binding-Feature-Component-model) (if it is available).

# Feature relations

## Relations
Relationships between a parent feature and its child features (or sub-features) are categorized as:
- **Mandatory:** child feature is required.
- **Optional:** child feature is optional.
- **Bundle relations (bundle type):** 
  - **and:** all the sub-features must be selected.
  - **or:** at least one of the sub-features must be selected.
  - **xor:** one of the sub-features must be selected.
  - **range:** the user defines the minimum and maximum sub-features to be selected.

In addition to the parental relationships between features, cross-tree constraints are allowed. The current available cross-tree constraints are:
- **A requires B:** – The selection of A in a product implies the selection of B.
- **A excludes B:** – A and B cannot be part of the same product.

## Constraints
- _Root_ feature cannot have a parent.
- _Bundle_ features can only have as parents _root_ or _abstract_ features.

# Feature model actions

Currently, the feature model provides three actions.
- **Clear errors:** removes the overlays that marked errors over the features.
- **Check unique feature labels:** verifies that all feature model elements contain different labels.
- **Import Splot Model:** SPLOT is an online website which put Software Product Lines research into practice ([website here](http://www.splot-research.org/)). This option allows to reuse the SPLOT feature models and convert them to VariaMos mxGraph models. In order to do that, you just need to find a SPLOT feature XML model code, and paste it, and confirm the transformation.

For example, for the last action, you can copy/paste this code, and you will see how to the SPLOT model is transformed into a VariaMos model.

```
<!--  This model was created online using SPLOT's Feature Model Editor (http://www.splot-research.org) on Sat, Dec 19, 2020 - 4:56 PM   -->
<feature_model name="E-shop">
<meta>
<data name="description">practice</data>
<data name="creator">SC-Tang</data>
<data name="address"/>
<data name="email">s1030490@mail.ncyu.edu.tw</data>
<data name="phone"/>
<data name="website"/>
<data name="organization">NCYU</data>
<data name="department"/>
<data name="date"/>
<data name="reference"/>
</meta>
<feature_tree> :r E-shop(_r) :m Catalogue23(_r_1) :m Payment(_r_2) :g (_r_2_6) [1,*] : Bank Transfer(_r_2_6_7) : Credit Card(_r_2_6_8) :m Security(_r_3) :g (_r_3_9) [1,1] : High(_r_3_9_10) : Standard(_r_3_9_11) :o Search(_r_5) :o Public report(_r_5_13) </feature_tree>
<constraints> constraint_1:_r_2_6_8 or ~_r_3_9_10 constraint_2:~_r_3_9_10 or ~_r_5_13 </constraints>
</feature_model>
```

# Feature model example
The next figure shows an example of a feature model.

![ProjectCS](https://i.ibb.co/TgTFVrN/Captura.jpg)