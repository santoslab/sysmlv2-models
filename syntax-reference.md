## HAMR SysML v2 Quick Syntax References

HAMR's SysML v2 system architecture modeling language subset is
the AADL SysML v2 subset being defined by an OMG working group. HAMR uses the
working group's library unchanged (`aadl.library`) and adds its own packages
(`hamr.aadl.library`); see the library's README:

https://github.com/santoslab/sysml-aadl-libraries/tree/main

Below are some quick syntax references for some of HAMR's SysML v2 AADL subset.

A model imports one of HAMR's packages, which re-export the working group's `AADL`
package: `private import HAMR::*;` or, for ROS 2 models that use HAMR's port
properties, `private import HAMR_AADL_Preview::*;` (it re-exports `HAMR`). Import
only one of them, and not `AADL::*` as well: in SysML v2 the same name imported
twice is hidden, not shared.

Base types are written `HAMR_Base_Types::<id>`, e.g. `HAMR_Base_Types::Boolean`,
`HAMR_Base_Types::Integer_32`, `HAMR_Base_Types::Float_64`.

### Package

```
package <id> {
  <import>*
  ⸨ <part>
  | <alias>
  ⸩*
}
```


### Import

```
<mod> import <id> ⸨ :: <id> )* ⸨ :: * ⸩? ;
```

```
<mod> ::= private
        | public
```

### Part

```
part def <id> :> <super> ⸨ <part-members>
                         | ; ⸩  
```

```
<super> ::= ⸨ AADL :: ⸩? ⸨ System 
                         | Processor
                         | Process 
                         | Thread 
                         | Abstract
                         | Data 
                         ⸩ 
          | <name>
          
<name> ::= <id> ⸨ :: <id> ⸩*

<part-members> ::= { <part-member>* }
```

`<part-member>`:

* A `System` can contain (sub) `System`, `Processor`, `Process`, and
  `Abstract` `<part-member>`, as well as ports and connections (described below).

* A `Processor` can contain attributes (described below).

* A `Process` can contain `Thread`, ports, and connections

* A `Thread` can contain ports, connections, and GUMBO contracts (described below).

* `Data`'s part member can contain field parts and attributes

   `<field-part> ::= part <id> : <name> ;`

   `<name>` should resolve to a `Data` or an enumeration.
   Attributes are described below.

* An enumeration (described below) 

### Port

* `DataPort`
 
  ```
  <mode> port <id> : DataPort { <mode> :>> type : <name> ; }
  ```

* `EventPort`

  ```
  <mode> port <id> : EventPort ;
  ```

* `EventDataPort`

  ```
  <mode> port <id> : EventDataPort { <mode> :>> type : <name> ; }
  ```

```
<mode> ::= in
         | out
```

The payload redefinition repeats the port's `<mode>`. `<name>` should resolve to
a `Data`; for an enumeration, name its wrapping `Data` (see Enumeration below).

### Connection

```
connection <id>: ⸨ AADL :: ⸩? PortConnection connect <id> to <name> ⸨ . <id> ⸩* ;
```

### Enumeration

```
enum def <id> { ⸨ ⸨ enum ⸩? <id> ; ⸩* }
```

To carry an enumeration on a port, or as an array's element type, wrap it in a
`Data`, the way the working group's `Base_Types` wrap scalars:

```
part def <wrapper-id> :> AADL::Data { :> value : <id> ; }
```

e.g. `part def Data_FanCmd :> AADL::Data { :> value : FanCmd; }`. HAMR treats the
wrapper as the enumeration itself. Data fields and GUMBO name the enumeration.

### Attribute

```
attribute :>> <name> = <attribute-rhs> ;
```

```
<attribute-rhs> ::= <name>
                  | <NUM> [ <id> ]
```

`<name>` should resolve to a `Data`, an enumeration, or an
`abstract` `attribute`.

### Alias

```
alias <id> for <name> ;
```

### GUMBO Contract

```
language "GUMBO" /*{

  ⸨ state ⸨ <id> : <name> ; ⸩* ⸩?
  
  ⸨ integration ⸨ <assume> 
                | <guarantee> 
                ⸩+ ⸩?
  
  ⸨ initialize ⸨ <modifies> ⸩? ⸨ <guarantee> ⸩* ⸩? 
  
  ⸨ functions ⸨ def <id> ( ⸨ <param> ⸨ , <param> ⸩* ⸩? ) : <name> := <exp> ; ⸩* ⸩?
  
  ⸨ compute ⸨ <modifies> ⸩?
            ⸨ <assume>
            | <guarantee>
            ⸩*
            ⸨ compute_cases ⸨ <compute-case> ⸩+ ⸩? 
            ⸨ <handle> ⸩* 
  ⸩?

}*/
```

```
<param> ::= <id> : <name>

<modifies> ::= <id> ⸨ , <id> ⸩* ;

<assume> ::= assume <id> ⸨ <MULTILINE_STRING> ⸩* : <exp> ;

<guarantee> ::= guarantee <id> ⸨ <MULTILINE_STRING> ⸩* : <exp> ;

<case> ::= case <id> ⸨ <MULTILINE_STRING> ⸩* : <case-assume>+ <case-guarantee>+

<case-assume> ::= assume ⸨ <MULTILINE_STRING> ⸩* : <exp> ;

<case-guarantee> ::= guarantee ⸨ <MULTILINE_STRING> ⸩* : <exp> ;
```
