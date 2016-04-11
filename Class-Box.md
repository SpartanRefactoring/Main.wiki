### Synopsis of Enum Box ###

```java
public enum Box { 
    /*
     * Utilities (16)
     */
        static Boolean box(boolean b); 
        static Byte box(byte b); 
        static Character box(char c); 
        static Double box(double d); 
        static Float box(float f); 
        static Integer box(int n); 
        static Long box(long l); 
        static Short box(short s); 
        static Boolean[] box(boolean[] bs); 
        static Byte[] box(byte[] bs); 
        static Character[] box(char[] cs); 
        static Double[] box(double[] ds); 
        static Float[] box(float[] fs); 
        static Integer[] box(int[] is); 
        static Long[] box(long[] ls); 
        static Short[] box(short[] ss); 
}
```

### Code ###

```java
// SSDLPedia
package il.ac.technion.cs.ssdl.utils;

import il.ac.technion.cs.ssdl.stereotypes.Utility;

/**
 * A utility class, with a collection of function to box primitive types in
 * their reference type equivalent representation. Similarly, this class offers
 * functions to box arrays of primitive types into their reference type
 * equivalent.
 * 
 * Author: Yossi Gil, the Technion.
 * See:  21/06/2008
 * See: Unbox
 */
@Utility public enum Box {
    // A namespace: no values to this enum
    ;
    /**
     * Box a boolean into a Boolean object.
     * 
     * b some boolean value
     * Return: a non-null Boolean with the value of
     *         c
     */
    public static Boolean box(final boolean b) {
        return Boolean.valueOf(b);
    }
    
    /**
     * Box a byte into a Byte object.
     * 
     * b some long value
     * Return: a non-null Long with the value of
     *         l
     */
    public static Byte box(final byte b) {
        return Byte.valueOf(b);
    }
    
    /**
     * Box a char into a Character object.
     * 
     * c some char value
     * Return: a non-null Character with the value
     *         of c
     */
    public static Character box(final char c) {
        return Character.valueOf(c);
    }
    
    /**
     * Box a double into a Double object.
     * 
     * d some double value
     * Return: a non-null Double with the value of
     *         d
     */
    public static Double box(final double d) {
        return Double.valueOf(d);
    }
    
    /**
     * Box a float into a Float object.
     * 
     * f some float value
     * Return: a non-null Float with the value of
     *         f
     */
    public static Float box(final float f) {
        return Float.valueOf(f);
    }
    
    /**
     * Box an int into an Integer object.
     * 
     * n some int value
     * Return: a non-null Integer with the value of
     *         n
     */
    public static Integer box(final int n) {
        return Integer.valueOf(n);
    }
    
    /**
     * Box a long into a Long object.
     * 
     * l some long value
     * Return: a non-null Long with the value of
     *         l
     */
    public static Long box(final long l) {
        return Long.valueOf(l);
    }
    
    /**
     * Box a short into a Short object.
     * 
     * s some short value
     * Return: a non-null Short with the value of
     *         s
     */
    public static Short box(final short s) {
        return Short.valueOf(s);
    }
    
    /**
     * Box an array of booleans into an array of
     * Booleans.
     * 
     * bs an array of booleans
     * Return: an array of Boolean of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Boolean[] box(final boolean bs[]) {
        final Boolean[] $ = new Boolean[bs.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(bs[i]);
        return $;
    }
    
    /**
     * Box an array of bytes into an array of Bytes.
     * 
     * bs an array of bytes
     * Return: an array of Byte of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Byte[] box(final byte bs[]) {
        final Byte[] $ = new Byte[bs.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(bs[i]);
        return $;
    }
    
    /**
     * Box an array of bytes into an array of
     * Characters.
     * 
     * cs an array of longs
     * Return: an array of Character of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Character[] box(final char cs[]) {
        final Character[] $ = new Character[cs.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(cs[i]);
        return $;
    }
    
    /**
     * Box an array of doubles into an array of
     * Doubles.
     * 
     * ds an array of doubles
     * Return: an array of Double of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Double[] box(final double ds[]) {
        final Double[] $ = new Double[ds.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(ds[i]);
        return $;
    }
    
    /**
     * Box an array of floats into an array of Float
     * s.
     * 
     * fs an array of floats
     * Return: an array of Float of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Float[] box(final float fs[]) {
        final Float[] $ = new Float[fs.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(fs[i]);
        return $;
    }
    
    /**
     * Box an array of ints into an array of Integer
     * s.
     * 
     * is an array of ints
     * Return: an array of Integer of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Integer[] box(final int is[]) {
        final Integer[] $ = new Integer[is.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(is[i]);
        return $;
    }
    
    /**
     * Box an array of longs into an array of Longs.
     * 
     * ls an array of longs
     * Return: an array of Long of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Long[] box(final long ls[]) {
        final Long[] $ = new Long[ls.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(ls[i]);
        return $;
    }
    
    /**
     * Box an array of shorts into an array of Short
     * s.
     * 
     * ss an array of shorts
     * Return: an array of Short of the same length as that of the
     *         parameter, and such that it in its ith position
     *         is the boxed value of the ith of the parameter
     */
    public static Short[] box(final short ss[]) {
        final Short[] $ = new Short[ss.length];
        for (int i = 0; i < $.length; i++)
            $[i] = box(ss[i]);
        return $;
    }
}
```

### Metrics ###
| Metric | Value |            Acronym             |                                                       Explanation                                                        |
|--------|-------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| LOC    |   233 | Lines Of Code                  | Total number of lines in the code                                                                                        |
| SCC    |    51 | SemiColons Count               | Total number of semicolon tokens found in the code.                                                                      |
| NOT    |   675 | Number Of Tokens               | Comments, whitespace and text which cannot be made into a token not included.                                            |
| VCC    |  5731 | Visible Characters Count       | The total number of non-white (i.e., not space, tab, newline, carriage return, form feed) characters.                    |
| CCC    |  1596 | Code Characters Count          | Total number of non-white characters in tokens. White space characters in string and character literals are not counted. |
| UIC    |    35 | Unique Identifiers Count       | The number of different identifiers found in the code                                                                    |
| WHC    |     3 | Weighted Horizontal Complexity | A heuritistic on horizontal complexity                                                                                   |

### Statistics ###
|        Statistic         | Value |
|-------------------------|-------|
| Average token length    | 2.4   |
| Tokens/line             | 2.9   |
| Visible characters/line | 25    |
| Code characters/line    | 6.8   |
| Semicolons/tokens       | 7%    |
| Comment text percentage | 72%   |

### Tokens by kind ###
| Token Kind  | Occurrences |
|-------------|-------------|
| KEYWORD     |         116 |
| OPERATOR    |          40 |
| LITERAL     |           8 |
| ID          |         215 |
| PUNCTUATION |         296 |
| COMMENT     |          19 |
| OTHER       |         333 |
