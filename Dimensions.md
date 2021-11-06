A dimension is a set of predicates used to slice data from a source table into subsets.

It's structure us as follows:

Firstly, a Criterion is a predicate used to test a row of data (object with properties):
```Typescript
/** A criterion used in the criteria of a dimension. */
export interface Criterion<TRow extends Row> {
	/** The key, or column name to test. */
	key: Key;

	/** The expected value. */
	value: Value;

	/** The predicate used to perform the test. */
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

