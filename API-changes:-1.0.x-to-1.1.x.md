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

    ->join('table_name_1', 'table_alias_1', QueryClause::clause('foo'))
    ->leftJoin('table_name_2', 'table_alias_2', QueryClause::clause('foo'))
    ->rightJoin('table_name_3', 'table_alias_3', QueryClause::clause('foo'))

with:

    ->join(Join::inner('table_name_1', 'table_alias_1', QueryClause::clause('foo')))
    ->join(Join::left('table_name_2', 'table_alias_2', QueryClause::clause('foo')))
    ->join(Join::right('table_name_3', 'table_alias_3', QueryClause::clause('foo')))

All the methods now use strict typing, but this should not cause any problems.

Application texts
=================

Application text management has been moved to a separate bundle. Displaying the texts in the other parts of Cantiga is no longer done through the `AppText` entity and `AppTextRepository`. Instead, two new interfaces were provided:

 * `Cantiga\Components\Application\AppTextHolderInterface`
 * `Cantiga\Components\Application\AppTextInterface`

The new service for accessing the application texts is: `cantiga.apptext.holder`.

To upgrade, find the calls like this in your source code:

    $this->getTextRepository()->getText('foo', $request, $this->getActiveProject());

And replace them to:

    $this->getTextHolder()->findText('foo', $this->getActiveProject());

Note that `findText()` does not take the request instance, and it always returns a text. There is no equivalent of old `AppTextRepository::getTextOrFalse()` method. Use the `$text->isPresent()` to check whether an application text has actually been found.

Locale provider
===============

The class `Cantiga\Metamodel\LocaleProvider` was rarely used outside services. The original class has been removed, and the new implementation is hidden behind the following interface: `\Cantiga\Components\Application\LocaleProviderInterface`. The service name `cantiga.locale` remains unchanged and points to the new implementation.