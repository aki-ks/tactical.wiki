Tactical provides a module for each conversion between two different bytecode intermedations.
They're all located in the [conversion](https://github.com/aki-ks/tactical/tree/master/conversion) directory.
Each of those provides a facade class in the package that should be straightforward to use:

- [Asm2Stack](https://github.com/aki-ks/tactical/blob/master/conversion/asm-stack/src/main/java/me/aki/tactical/conversion/Asm2Stack.java)
- [Stack2Asm](https://github.com/aki-ks/tactical/blob/master/conversion/asm-stack/src/main/java/me/aki/tactical/conversion/Stack2Asm.java)
- [Ref2Stack](https://github.com/aki-ks/tactical/blob/master/conversion/stack-ref/src/main/java/me/aki/tactical/conversion/Ref2Stack.java)
- [Stack2Ref](https://github.com/aki-ks/tactical/blob/master/conversion/stack-ref/src/main/java/me/aki/tactical/conversion/Stack2Ref.java)

# Example
```java
// Some InputStream that provides the bytecode
InputStream in = new FileInputStream(new File("Test.class"));

// We're converting a '.class' file into a Classfile with StackBodies using objectweb asm as backend.
// If we don't care about debug informations such as line numbers, we can pass the `SKIP_DEBUG` flag to asm.
Classfile classfile = Asm2Stack.convert(new ClassReader(in), ClassReader.SKIP_DEBUG);

// We do now have a classfile where all methods have StackBodies.
// This call converts and replaces all StackBodies against RefBodies.
Stack2Ref.convert(classfile);

// Here we could apply some transformations to the classfile.
// You can of course do transformation in any phase/intermediation.

// Let's go back to the stack intermediation again.
// We convert the RefBodies into StackBodies.
Ref2Stack.convert(classfile);

// Finally we convert from Stack the stack intermediation back to bytecode.
byte[] bytecode = Stack2Asm.toBytecode(classfile);

FileOutputStream fos = new FileOutputStream("Test.class");
fos.write(bytecode);
fos.close();
```
