# Default Supported Types

The following is a table outlining the default behaviour of JFixture. This applies if no customisations or custom builders have been added to the JFixture instance.

<table>
  <tbody>
    <tr>
      <th>Data Type</th>
      <th>Value/s</th>
    </tr>
    <tr>
      <td>Boolean</td>
      <td>Alternate between TRUE and FALSE</td>
    </tr>
    <tr>
      <td>Number*</td>
      <td>Random integer; range from [1-127], then [128-32766], etc</td>
    </tr>
    <tr>
      <td>String</td>
      <td>UUID**</td>
    </tr>
    <tr>
      <td colspan="1">UUID</td>
      <td colspan="1">UUID</td>
    </tr>
    <tr>
      <td colspan="1">Character</td>
      <td colspan="1">Random; 'a'-'z'</td>
    </tr>
    <tr>
      <td colspan="1">Date</td>
      <td colspan="1">Random; now +-2 years</td>
    </tr>
    <tr>
      <td colspan="1">Calendar</td>
      <td colspan="1">Gregorian, random date; now +-2 years</td>
    </tr>
    <tr>
      <td colspan="1">Primitives</td>
      <td colspan="1">Boxed equivilant</td>
    </tr>
    <tr>
      <td colspan="1">Array</td>
      <td colspan="1">Populated array***</td>
    </tr>
    <tr>
      <td colspan="1">Iterable, List</td>
      <td colspan="1">Populated ArrayList***</td>
    </tr>
    <tr>
      <td colspan="1">Map</td>
      <td colspan="1">Populated HashMap***</td>
    </tr>
    <tr>
      <td colspan="1">Set</td>
      <td colspan="1">Populated HashSet***</td>
    </tr>
    <tr>
      <td colspan="1">Queue</td>
      <td colspan="1">Populated ArrayDeque***</td>
    </tr>
    <tr>
      <td colspan="1">Enum</td>
      <td colspan="1">Shuffles values and cycles through them</td>
    </tr>
    <tr>
      <td colspan="1">Type/Class</td>
      <td colspan="1">Invokes smallest constructor</td>
    </tr>
    <tr>
      <td colspan="1">Abstract Class/Interface</td>
      <td colspan="1">Undefined****</td>
    </tr>
  </tbody>
</table>

*Supported Numbers are Byte, Short, Integer, Long, Float, Double, BigDecimal, BigInteger and their primitive versions where applicable

**Prefixed with field/property name where applicable

***All collection type objects are populated with 3 items by default

****For abstract classes/interfaces not covered by the default behaviour a SubTypeCustomisation could be used.

# Default Creation Methods

This is process involved in creating a type

1. Construct instance of requested type
    1. Priority given to constructors, ordered by ascending parameter count
    2. If that fails look for factory methods (public, static methods with return type assignable to declaring type), ordered by ascending parameter count
2. Create instances of all parameter types
3. Invoke construction method (constructor or factory method) with parameters values
4. Find all settable properties (getter, setter pairs with one argument in the setter)
    1. Create instance of parameter type
    2. Call the setter with the parameter instance
    3. Repeat for all settable properties
5. Find all settable fields (public, non-final, non-static)
    1. Create instance of field type
    2. Invoke set method on the field with the parameter instance
    3. Repeat for all settable fields
6. Return object

If a recursive call (Type Foo has property Bar which has property Foo) is identified JFixture will throw an exception with a detailed error message explaining which type caused the problem. You should redesign your classes to remove the cyclic dependency, or customise JFixture to prevent it resolving the problem area.