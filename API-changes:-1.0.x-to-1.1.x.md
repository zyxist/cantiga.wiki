This is the summary of backward-incompatible API changes between the major releases of Cantiga Project: 1.0.x to 1.1.x. Any custom code must be ported to the new API during the migration to the new release. The incompatibilities are a result of stabilizing the final API of Cantiga in `Cantiga\Components` namespace, with adding strict type control and removing some inconsistencies.

QueryBuilder
============

The following classes were moved from `Cantiga\Metamodel` to `Cantiga\Components\Data\Sql` namespace:

* `QueryBuilder`
* `QueryClause`
* `QueryOperator`
* `Join`
* `QueryElement` (renamed to `QueryElementInterface`)

The way of constructing JOIN clauses now consistently uses `Join` instances. Replace the following `QueryBuilder` code:

{{{
  ->join('table_name_1', 'table_alias_1', QueryClause::clause('foo'))
  ->leftJoin('table_name_2', 'table_alias_2', QueryClause::clause('foo'))
  ->rightJoin('table_name_3', 'table_alias_3', QueryClause::clause('foo'))
}}}

with:

{{{
  ->join(Join::inner('table_name_1', 'table_alias_1', QueryClause::clause('foo')))
  ->join(Join::left('table_name_2', 'table_alias_2', QueryClause::clause('foo')))
  ->join(Join::right('table_name_3', 'table_alias_3', QueryClause::clause('foo')))
}}}

All the methods now use strict typing, but this should not cause any problems.