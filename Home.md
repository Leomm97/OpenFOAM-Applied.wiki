I am going to track a value from a sampledSet

** Copying the existing sampleSets code
Copy the src code of the sampledSets

```bash
cp -r $FOAM_SRC/functionObjects/field/interfaceHeight sample2Dfields
cd sample2Dfields
mkdir Make
touch Make/files; touch Make/options
```
In 'files' we have to write:
```cpp
sample2Dfields.C
LIB = $(FOAM_USER_LIBBIN)/libsample2DfieldsFunctionObject
```