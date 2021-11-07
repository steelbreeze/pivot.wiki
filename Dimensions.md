A dimension is a set of predicates used to slice data from a source table into subsets.

It's structure is built up as follows:

Firstly, a Criterion is a predicate used to test a row of data (object with properties):
```Typescript
export interface Criterion<TRow extends Row> {
	key: Key;
	value: Value;
	predicate: Predicate<TRow>;
}
```
By default, the predicate is: ```(row: TRow) => row[key] === value```, but this can be overridden if a more complex criterion is required.

Next, Criteria is assembled as a set of Criterion, this is just a simple array:
```Typescript
export type Criteria<TRow extends Row> = Array<Criterion<TRow>>;
```
This allows for more complex criteria to be built and maintaining the associated metadata.

Finally, the Dimension is a set of Criteria:
```Typescript
export type Dimension<TRow extends Row> = Array<Criteria<TRow>>;
```
## Creating dimensions
The simplest way to create dimensions is with a set of values and the property name that you'll be checking:
```Typescript
const x = pivot.dimension([1, 2, 3], 'a');
```
This creates a simple dimension, with 3 values for the property ```'a'```; the dimension ```x``` will look like this:
```Typescript
[[{ key: 'a', value: 1, predicate: row => row['a'] === 1 }],
 [{ key: 'a', value: 2, predicate: row => row['a'] === 2 }],
 [{ key: 'a', value: 3, predicate: row => row['a'] === 3 }]]
``` 
During the creation of a cube, the source data will be _sliced_ based on the predicates defines in the dimension; in this case the result will be an x axis with three slices, the first where a equals 1, the second where a equals 2 and the third where a equals 3.

> Note: the keys and values aren't actually used in the core library, just the predicate is; key and value are preserved for your use in labelling axes when displaying results.

### Derived dimensions
If you don't know the values you expect, call to ```distinct``` will extract the set of values for a given property:
```Typescript
const y = pivot.dimension(pivot.distinct(data, 'b').sort(), 'b');
```
In this example, the result of the call to ```distinct``` are also sorted.