## Contents

- [Contents](#contents)
- [JDBC Status](#jdbc-status)
  - [Summary](#summary)
  - [JDBC acceptance criteria](#jdbc-acceptance-criteria)
  - [Near API support tasks](#near-api-support-tasks)
    - [`java.sql` package](#javasql-package)
      - [`java.sql.Connection` interface](#javasqlconnection-interface)
      - [`java.sql.DatabaseMetaData` interface](#javasqldatabasemetadata-interface)
      - [`java.sql.ParameterMetaData` interface](#javasqlparametermetadata-interface)
      - [`java.sql.PreparedStatement` interface](#javasqlpreparedstatement-interface)
      - [`java.sql.ResultSet` interface](#javasqlresultset-interface)
      - [`java.sql.ResultSetMetaData` interface](#javasqlresultsetmetadata-interface)
      - [`java.sql.Statement` interface](#javasqlstatement-interface)
      - [`java.sql.Wrapper` interface](#javasqlwrapper-interface)
- [Data model](#data-model)
- [Links](#links)

## JDBC Status

### Summary

The following things are known to have issues or are not supported yet while is
supported by Tarantool itself:

- No escape syntax support.
- No batch execution.
- Metainfo need to be verified.
- No In/Out parameters metadata provided for prepared statements.
- ResultSet metainfo is not fully implemented.

This is not an exhaustive list.

### JDBC acceptance criteria

Here is a potential list of software to test JDBC completeness coverage level:

Web apps:
- [External SQL Storage for TeamCity](https://confluence.jetbrains.com/display/TCD18/Setting+up+an+External+Database)
- [CMS written in Java](https://en.wikipedia.org/wiki/List_of_content_management_systems#Java)
- [Business Process Engines](https://en.wikipedia.org/wiki/List_of_BPMN_2.0_engines#List_of_BPMN_2.0_engines)

Libraries / Frameworks:
- [Quartz](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/configuration/ConfigJobStoreTX.html)
- [Spring Security (built-in JdbcDaoImpl)](https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#appendix-schema)

Dev apps / Clients:
- [IntelliJ IDEA - Database Window](https://www.jetbrains.com/help/idea/database-tool-window.html)
- [SQL Ectron](https://sqlectron.github.io/)
- [LibreOffice Database](https://help.libreoffice.org/Common/JDBC_Connection)
- [Squirrel SQL Client](http://squirrel-sql.sourceforge.net/index.php?page=screenshots)
- [SQL Workbench/J](http://www.sql-workbench.eu/getting-started.html)

### Near API support tasks

#### `java.sql` package

| Interface           | Required | Supported | Covered | Details               |
| ------------------- | -------- | --------- | ------- | --------------------- |
| Connection          | 32       | 19        | 12      |                       |
| DatabaseMetaData    | 176      | 52        | 20      |                       |
| Driver              | 7        | 7         | 4       |                       |
| ParameterMetaData   | 9        | 0         | 0       | [#173][#173]          |
| PreparedStatement   | 34       | 27        | 12      |                       |
| ResultSet           | 56       | 47        | 16      |                       |
| ResultSetMetaData   | 21       | 3         | 3       |                       |
| Statement           | 37       | 17        | 12      |                       |
| Wrapper             | 16       | 12        | 12      |                       |

##### `java.sql.Connection` interface

| Method                                  | Milestone    | Details                      |
| --------------------------------------- | ------------ | ---------------------------- |
| abort(Executor)                         | MVP          | [#71][#71]                   |
| getClientInfo()                         | MVP          | [#74][#74]                   |
| getClientInfo(String)                   | MVP          | [#74][#74]                   |
| nativeSQL(String)                       | MVP          | [#76][#76]                   |
| setClientInfo(Properties)               | MVP          | [#74][#74]                   |
| setClientInfo(String, String)           | MVP          | [#74][#74]                   |
| commit()                                | transactions | [#63][#63]; blocked          |
| getAutoCommit()                         | transactions | [#63][#63]; blocked          |
| getTransactionIsolation()               | transactions | [#103][#103]; blocked        |
| rollback()                              | transactions | [#63][#63]; blocked          |
| setAutoCommit(boolean)                  | transactions | [#63][#63]; blocked          |
| setReadOnly(boolean)                    | transactions | [#176][#176]; blocked        |
| setTransactionIsolation(int)            | transactions | [#103][#103]; blocked        |

##### `java.sql.DatabaseMetaData` interface

| Method                                                     | Milestone | Details                     |
| ---------------------------------------------------------- | --------- | --------------------------- |
| allProceduresAreCallable()                                 | metadata  | [#110][#110]                |
| allTablesAreSelectable()                                   | metadata  | [#110][#110]                |
| autoCommitFailureClosesAllResultSets()                     | metadata  | [#112][#112]                |
| dataDefinitionCausesTransactionCommit()                    | metadata  | [#112][#112]                |
| dataDefinitionIgnoredInTransactions()                      | metadata  | [#112][#112]                |
| doesMaxRowSizeIncludeBlobs()                               | metadata  | [#109][#109]                |
| generatedKeyAlwaysReturned()                               | metadata  | [#112][#112]                |
| getBestRowIdentifier(String, String, String, int, boolean) | metadata  | [#114][#114]                |
| getCatalogs()                                              | metadata  | [#105][#105]                |
| getClientInfoProperties()                                  | metadata  | [#74][#74]                  |
| getColumnPrivileges(String, String, String, String)        | metadata  | [#115][#115]                |
| getCrossReference(String x 6)                              | metadata  | [#116][#116]                |
| getDatabaseMajorVersion()                                  | metadata  | [#106][#106]                |
| getDatabaseMinorVersion()                                  | metadata  | [#106][#106]                |
| getDefaultTransactionIsolation()                           | metadata  | [#108][#108]                |
| getExportedKeys(String, String, String)                    | metadata  | [#116][#116]                |
| getExtraNameCharacters()                                   | metadata  | [#105][#105]                |
| getFunctionColumns(String, String, String, String)         | metadata  | [#118][#118]                |
| getFunctions(String, String, String)                       | metadata  | [#104][#104]                |
| getIdentifierQuoteString()                                 | metadata  | [#105][#105]                |
| getImportedKeys(String, String, String)                    | metadata  | [#116][#116]                |
| getIndexInfo(String, String, String, boolean, boolean)     | metadata  | [#117][#117]                |
| getMaxBinaryLiteralLength()                                | metadata  | [#105][#105]                |
| getMaxCatalogNameLength()                                  | metadata  | [#105][#105]                |
| getMaxCharLiteralLength()                                  | metadata  | [#105][#105]                |
| getMaxColumnNameLength()                                   | metadata  | [#105][#105]                |
| getMaxColumnsInGroupBy()                                   | metadata  | [#109][#109]                |
| getMaxColumnsInIndex()                                     | metadata  | [#109][#109]                |
| getMaxColumnsInOrderBy()                                   | metadata  | [#109][#109]                |
| getMaxColumnsInSelect()                                    | metadata  | [#109][#109]                |
| getMaxColumnsInTable()                                     | metadata  | [#109][#109]                |
| getMaxConnections()                                        | metadata  | [#109][#109]                |
| getMaxCursorNameLength()                                   | metadata  | [#105][#105]                |
| getMaxIndexLength()                                        | metadata  | [#105][#105]                |
| getMaxLogicalLobSize()                                     | metadata  | [#109][#109]                |
| getMaxProcedureNameLength()                                | metadata  | [#105][#105]                |
| getMaxRowSize()                                            | metadata  | [#109][#109]                |
| getMaxSchemaNameLength()                                   | metadata  | [#105][#105]                |
| getMaxStatementLength()                                    | metadata  | [#105][#105]                |
| getMaxStatements()                                         | metadata  | [#109][#109]                |
| getMaxTableNameLength()                                    | metadata  | [#105][#105]                |
| getMaxTablesInSelect()                                     | metadata  | [#109][#109]                |
| getMaxUserNameLength()                                     | metadata  | [#105][#105]                |
| getNumericFunctions()                                      | metadata  | [#82][#82]                  |
| getProcedureColumns(String, String, String, String)        | metadata  | [#118][#118]                |
| getProcedureTerm()                                         | metadata  | [#104][#104]                |
| getProcedures(String, String, String)                      | metadata  | [#105][#105]                |
| getSchemaTerm()                                            | metadata  | [#105][#105]                |
| getSchemas()                                               | metadata  | [#105][#105]                |
| getSchemas(String, String)                                 | metadata  | [#105][#105]                |
| getSearchStringEscape()                                    | metadata  | [#119][#119]                |
| getStringFunctions()                                       | metadata  | [#82][#82]                  |
| getSystemFunctions()                                       | metadata  | [#82][#82]                  |
| getTablePrivileges(String, String, String)                 | metadata  | [#115][#115]                |
| getTables(String, String, String, String[])                | metadata  | [#107][#107]                |
| getTimeDateFunctions()                                     | metadata  | [#82][#82]                  |
| getTypeInfo()                                              | metadata  | [#113][#113]                |
| storesMixedCaseIdentifiers()                               | metadata  | [#105][#105]                |
| storesUpperCaseIdentifiers()                               | metadata  | [#105][#105]                |
| supportsANSI92EntryLevelSQL()                              | metadata  | [#108][#108]                |
| supportsANSI92FullSQL()                                    | metadata  | [#108][#108]                |
| supportsANSI92IntermediateSQL()                            | metadata  | [#108][#108]                |
| supportsAlterTableWithAddColumn()                          | metadata  | [#108][#108]                |
| supportsAlterTableWithDropColumn()                         | metadata  | [#108][#108]                |
| supportsBatchUpdates()                                     | metadata  | [#108][#108]                |
| supportsCatalogsInDataManipulation()                       | metadata  | [#108][#108]                |
| supportsCatalogsInIndexDefinitions()                       | metadata  | [#108][#108]                |
| supportsCatalogsInPrivilegeDefinitions()                   | metadata  | [#108][#108]                |
| supportsCatalogsInProcedureCalls()                         | metadata  | [#108][#108]                |
| supportsCatalogsInTableDefinitions()                       | metadata  | [#108][#108]                |
| supportsColumnAliasing()                                   | metadata  | [#108][#108]                |
| supportsConvert()                                          | metadata  | [#108][#108]                |
| supportsConvert(int fromType, int toType)                  | metadata  | [#108][#108]                |
| supportsCoreSQLGrammar()                                   | metadata  | [#108][#108]                |
| supportsCorrelatedSubqueries()                             | metadata  | [#108][#108]                |
| supportsDataDefinitionAndDataManipulationTransactions()    | metadata  | [#108][#108]                |
| supportsDataManipulationTransactionsOnly()                 | metadata  | [#108][#108]                |
| supportsDifferentTableCorrelationNames()                   | metadata  | [#108][#108]                |
| supportsExpressionsInOrderBy()                             | metadata  | [#108][#108]                |
| supportsExtendedSQLGrammar()                               | metadata  | [#108][#108]                |
| supportsFullOuterJoins()                                   | metadata  | [#108][#108]                |
| supportsGetGeneratedKeys()                                 | metadata  | [#108][#108]                |
| supportsGroupBy()                                          | metadata  | [#108][#108]                |
| supportsGroupByBeyondSelect()                              | metadata  | [#108][#108]                |
| supportsGroupByUnrelated()                                 | metadata  | [#108][#108]                |
| supportsIntegrityEnhancementFacility()                     | metadata  | [#108][#108]                |
| supportsLikeEscapeClause()                                 | metadata  | [#108][#108]                |
| supportsLimitedOuterJoins()                                | metadata  | [#108][#108]                |
| supportsMinimumSQLGrammar()                                | metadata  | [#108][#108]                |
| supportsMixedCaseIdentifiers()                             | metadata  | [#105][#105] + [#108][#108] |
| supportsMixedCaseQuotedIdentifiers()                       | metadata  | [#105][#105] + [#108][#108] |
| supportsMultipleOpenResults()                              | metadata  | [#108][#108]                |
| supportsMultipleResultSets()                               | metadata  | [#108][#108]                |
| supportsMultipleTransactions()                             | metadata  | [#108][#108]                |
| supportsNamedParameters()                                  | metadata  | [#108][#108]                |
| supportsNonNullableColumns()                               | metadata  | [#108][#108]                |
| supportsOpenCursorsAcrossCommit()                          | metadata  | [#108][#108]                |
| supportsOpenCursorsAcrossRollback()                        | metadata  | [#108][#108]                |
| supportsOpenStatementsAcrossCommit()                       | metadata  | [#108][#108]                |
| supportsOpenStatementsAcrossRollback()                     | metadata  | [#108][#108]                |
| supportsOrderByUnrelated()                                 | metadata  | [#108][#108]                |
| supportsOuterJoins()                                       | metadata  | [#108][#108]                |
| supportsPositionedDelete()                                 | metadata  | [#108][#108]                |
| supportsPositionedUpdate()                                 | metadata  | [#108][#108]                |
| supportsRefCursors()                                       | metadata  | [#108][#108]                |
| supportsSavepoints()                                       | metadata  | [#108][#108]                |
| supportsSchemasInDataManipulation()                        | metadata  | [#108][#108]                |
| supportsSchemasInIndexDefinitions()                        | metadata  | [#108][#108]                |
| supportsSchemasInPrivilegeDefinitions()                    | metadata  | [#108][#108]                |
| supportsSchemasInProcedureCalls()                          | metadata  | [#108][#108]                |
| supportsSchemasInTableDefinitions()                        | metadata  | [#108][#108]                |
| supportsSelectForUpdate()                                  | metadata  | [#108][#108]                |
| supportsStatementPooling()                                 | metadata  | [#108][#108]                |
| supportsStoredFunctionsUsingCallSyntax()                   | metadata  | [#82][#82] + [#108][#108]   |
| supportsStoredProcedures()                                 | metadata  | [#82][#82] + [#108][#108]   |
| supportsSubqueriesInComparisons()                          | metadata  | [#108][#108]                |
| supportsSubqueriesInExists()                               | metadata  | [#108][#108]                |
| supportsSubqueriesInIns()                                  | metadata  | [#108][#108]                |
| supportsSubqueriesInQuantifieds()                          | metadata  | [#108][#108]                |
| supportsTableCorrelationNames()                            | metadata  | [#108][#108]                |
| supportsTransactionIsolationLevel(int)                     | metadata  | [#108][#108]                |
| supportsTransactions()                                     | metadata  | [#108][#108]                |
| supportsUnion()                                            | metadata  | [#108][#108]                |
| supportsUnionAll()                                         | metadata  | [#108][#108]                |

##### `java.sql.ParameterMetaData` interface

| Method                     | Milestone    | Details      |
| -------------------------- | ------------ | ------------ |
| getParameterClassName(int) | transactions | [#173][#173] |
| getParameterCount()        | transactions | [#173][#173] |
| getParameterMode(int)      | transactions | [#173][#173] |
| getParameterType(int)      | transactions | [#173][#173] |
| getParameterTypeName(int)  | transactions | [#173][#173] |
| getPrecision(int)          | transactions | [#173][#173] |
| getScale(int)              | transactions | [#173][#173] |
| isNullable(int)            | transactions | [#173][#173] |
| isSigned(int)              | transactions | [#173][#173] |

##### `java.sql.PreparedStatement` interface

| Method                                  | Milestone    | Details             |
| --------------------------------------- | ------------ | ------------------- |
| addBatch()                              | MVP          | [#62][#62]          |
| getParameterMetaData()                  | transactions | [#173][#173]        |
| setAsciiStream(int, InputStream, long)  |              |                     |
| setBinaryStream(int, InputStream, long) |              |                     |
| setCharacterStream(int, Reader, int)    |              |                     |
| setCharacterStream(int, Reader, long)   |              |                     |
| setObject(int, Object, SQLType)         |              |                     |
| setObject(int, Object, SQLType, int)    |              |                     |

##### `java.sql.ResultSet` interface

| Method                                        | Milestone    | Details             |
| --------------------------------------------- | ------------ | ------------------- |
| wasNull()                                     | MVP          | [#179][#179]        |
| getDate(String, Calendar)                     | transactions | [#91][#91]; blocked |
| getDate(int, Calendar)                        | transactions | [#91][#91]; blocked |
| getTime(String, Calendar)                     | transactions | [#91][#91]; blocked |
| getTime(int, Calendar)                        | transactions | [#91][#91]; blocked |
| getTimestamp(String, Calendar)                | transactions | [#91][#91]; blocked |
| getTimestamp(int, Calendar)                   | transactions | [#91][#91]; blocked |
| setFetchSize(int)                             | transactions | [#178][#178]        |
| getFetchSize()                                | transactions | [#178][#178]        |

##### `java.sql.ResultSetMetaData` interface

| Method                    | Milestone | Details |
| ------------------------- | --------- | ------- |
| getCatalogName(int)       |           |         |
| getColumnClassName(int)   |           |         |
| getColumnDisplaySize(int) |           |         |
| getColumnType(int)        |           |         |
| getColumnTypeName(int)    |           |         |
| getPrecision(int)         |           |         |
| getScale(int)             |           |         |
| getSchemaName(int)        |           |         |
| getTableName(int)         |           |         |
| isAutoIncrement(int)      |           |         |
| isCaseSensitive(int)      |           |         |
| isCurrency(int)           |           |         |
| isDefinitelyWritable(int) |           |         |
| isNullable(int)           |           |         |
| isReadOnly(int)           |           |         |
| isSearchable(int)         |           |         |
| isSigned(int)             |           |         |
| isWritable(int)           |           |         |

##### `java.sql.Statement` interface

| Method                               | Milestone    | Details            |
| ------------------------------------ | ------------ | ------------------ |
| addBatch(String)                     | MVP          | [#62][#62]         |
| clearBatch()                         | MVP          | [#62][#62]         |
| executeBatch()                       | MVP          | [#62][#62]         |
| closeOnCompletion()                  | MVP          | [#180][#180]       |
| isCloseOnCompletion()                | MVP          | [#180][#180]       |
| isPoolable()                         | MVP          | [#181][#181]       |
| setPoolable(boolean)                 | MVP          | [#181][#181]       |
| getMoreResults()                     | MVP          | [#182][#182]       |
| executeLargeBatch()                  |              |                    |
| executeLargeUpdate(String)           |              |                    |
| getLargeMaxRows()                    |              |                    |
| getLargeUpdateCount()                |              |                    |
| getMaxFieldSize()                    |              |                    |
| getQueryTimeout()                    |              |                    |
| setEscapeProcessing(boolean)         |              |                    |
| setLargeMaxRows(long)                |              |                    |
| setMaxFieldSize(int)                 |              |                    |
| setQueryTimeout(int)                 |              |                    |
| getFetchSize()                       | transactions | [#178][#178]       |
| setFetchSize(int)                    | transactions | [#178][#178]       |

##### `java.sql.Wrapper` interface

| Method                                   | Milestone    | Details      |
| ---------------------------------------- | ------------ | ------------ |
| DataSource.isWrapperFor(Class<?>)        | MVP          | [#175][#175] |
| DataSource.unwrap(Class<T>)              | MVP          | [#175][#175] |
| ParameterMetaData.isWrapperFor(Class<?>) | transactions | [#173][#173] |
| ParameterMetaData.unwrap(Class<T>)       | transactions | [#173][#173] |

[#62]: https://github.com/tarantool/tarantool-java/issues/62
[#63]: https://github.com/tarantool/tarantool-java/issues/63
[#64]: https://github.com/tarantool/tarantool-java/issues/64
[#65]: https://github.com/tarantool/tarantool-java/issues/65
[#66]: https://github.com/tarantool/tarantool-java/issues/66
[#67]: https://github.com/tarantool/tarantool-java/issues/67
[#68]: https://github.com/tarantool/tarantool-java/issues/68
[#69]: https://github.com/tarantool/tarantool-java/issues/69
[#70]: https://github.com/tarantool/tarantool-java/issues/70
[#71]: https://github.com/tarantool/tarantool-java/issues/71
[#73]: https://github.com/tarantool/tarantool-java/issues/73
[#74]: https://github.com/tarantool/tarantool-java/issues/74
[#75]: https://github.com/tarantool/tarantool-java/issues/75
[#76]: https://github.com/tarantool/tarantool-java/issues/76
[#77]: https://github.com/tarantool/tarantool-java/issues/77
[#78]: https://github.com/tarantool/tarantool-java/issues/78
[#82]: https://github.com/tarantool/tarantool-java/issues/82
[#85]: https://github.com/tarantool/tarantool-java/issues/85
[#86]: https://github.com/tarantool/tarantool-java/issues/86
[#91]: https://github.com/tarantool/tarantool-java/issues/91
[#103]: https://github.com/tarantool/tarantool-java/issues/103
[#104]: https://github.com/tarantool/tarantool-java/issues/104
[#105]: https://github.com/tarantool/tarantool-java/issues/105
[#106]: https://github.com/tarantool/tarantool-java/issues/106
[#107]: https://github.com/tarantool/tarantool-java/issues/107
[#108]: https://github.com/tarantool/tarantool-java/issues/108
[#109]: https://github.com/tarantool/tarantool-java/issues/109
[#110]: https://github.com/tarantool/tarantool-java/issues/110
[#112]: https://github.com/tarantool/tarantool-java/issues/112
[#113]: https://github.com/tarantool/tarantool-java/issues/113
[#114]: https://github.com/tarantool/tarantool-java/issues/114
[#115]: https://github.com/tarantool/tarantool-java/issues/115
[#116]: https://github.com/tarantool/tarantool-java/issues/116
[#117]: https://github.com/tarantool/tarantool-java/issues/117
[#118]: https://github.com/tarantool/tarantool-java/issues/118
[#119]: https://github.com/tarantool/tarantool-java/issues/119
[#120]: https://github.com/tarantool/tarantool-java/issues/120
[#173]: https://github.com/tarantool/tarantool-java/issues/173
[#174]: https://github.com/tarantool/tarantool-java/issues/174
[#175]: https://github.com/tarantool/tarantool-java/issues/175
[#176]: https://github.com/tarantool/tarantool-java/issues/176
[#177]: https://github.com/tarantool/tarantool-java/issues/177
[#178]: https://github.com/tarantool/tarantool-java/issues/178
[#179]: https://github.com/tarantool/tarantool-java/issues/179
[#180]: https://github.com/tarantool/tarantool-java/issues/180
[#181]: https://github.com/tarantool/tarantool-java/issues/181
[#182]: https://github.com/tarantool/tarantool-java/issues/182

## Data model

Tarantool/SQL types are [going to be more strict][static_types], so tables
below will be updated to reflect current Tarantool and Tarantool/SQL types.

Mapping from Tarantool/SQL types into JDBC and Java types:

| Tarantool/SQL | JDBC            | Java               | Supported? | Details                                                     |
| ------------- | --------------- | ------------------ | ---------- | ----------------------------------------------------------- |
| BOOL          | Types.BOOLEAN   | boolean            | No         | only in 2.2 [#92][#92]                                      |
| BOOLEAN       | Types.BOOLEAN   | boolean            | No         | only in 2.2 [#92][#92]                                      |
| FLOAT         | Types.FLOAT     | double             | Yes        |                                                             |
| DOUBLE        | Types.DOUBLE    | double             | Yes        |                                                             |
| REAL          | Types.REAL      | float              | Yes        |                                                             |
| INT           | Types.INTEGER   | BigInteger         | No         | see also [#3810][#3810]; no select to BigInteger [#92][#92] |
| INTEGER       | Types.INTEGER   | BigInteger         | No         | see also [#3810][#3810]                                     |
| DECIMAL       | Types.DECIMAL   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| DECIMAL(N)    | Types.DECIMAL   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| DECIMAL(N, M) | Types.DECIMAL   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| NUMERIC       | Types.NUMERIC   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| NUMERIC(N)    | Types.NUMERIC   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| NUMERIC(N, M) | Types.NUMERIC   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| NUM           | Types.NUMERIC   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| NUM(N)        | Types.NUMERIC   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| NUM(N, M)     | Types.NUMERIC   | BigDecimal         | No         | blocked by [#692][#692] and [#3672][#3672]                  |
| DATE          | Types.DATE      | java.sql.Date      | No         | blocked by [#3694][#3694]                                   |
| TIME          | Types.TIME      | java.sql.Time      | No         | blocked by [#3694][#3694]                                   |
| TIMESTAMP     | Types.TIMESTAMP | java.sql.Timestamp | No         | blocked by [#3694][#3694]                                   |
| CHAR(N)       | Types.CHAR      | String             | No         | blocked by [#3665][#3665]                                   |
| VARCHAR(N)    | Types.VARCHAR   | String             | Yes        |                                                             |
| TEXT          | Types.VARCHAR   | String             | Yes        |                                                             |
| SCALAR        |                 |                    | No         | only binary strings are tested [#92][#92]                   |

Mapping from Tarantool/SQL types into [Tarantool native types][native_types]
(space format / index format) and additional Tarantool/SQL constraints (for reference):

| Tarantool/SQL | Tarantool native | Tarantool/SQL constraints                                                               |
| ------------- | ---------------- | --------------------------------------------------------------------------------------- |
| BOOL          | boolean          | true / false (only in 2.2)                                                              |
| BOOLEAN       | boolean          | true / false (only in 2.2)                                                              |
| FLOAT         | number           | float64 for insert, native number (int+fp) for select                                   |
| DOUBLE        | number           | float64 for insert, native number (int+fp) for select                                   |
| REAL          | number           | float64 for insert, native number (int+fp) for select                                   |
| INT           | integer          | -2^63 .. 2^63-1 for insert, native integer (-2^63 .. 2^64-1) for select; [#3810][#3810] |
| INTEGER       | integer          | -2^63 .. 2^63-1 for insert, native integer (-2^63 .. 2^64-1) for select; [#3810][#3810] |
| VARCHAR(N)    | string           | native string (of any length)                                                           |
| TEXT          | string           | native string (of any length)                                                           |
| SCALAR        | scalar           | native scalar                                                                           |

Tarantool native types, msgpack and Lua types (for reference):

| Tarantool native | Msgpack                                               | Lua                                                   |
| ---------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| integer          | nil, pos/neg fixint, int/uint 8/16/32/64              | nil/box.NULL, number, cdata(int64_t), cdata(uint64_t) |
| number           | nil, pos/neg fixint, int/uint 8/16/32/64, float 32/64 | nil/box.NULL, number, cdata(int64_t), cdata(uint64_t) |
| string           | nil, fixstr, str 8/16/32                              | nil/box.NULL, string                                  |
| scalar           | all above, bin 8/16/32, bool                          | all above, bool                                       |

[native_types]: https://tarantool.io/en/doc/2.1/book/box/data_model/#indexed-field-types
[static_types]: https://github.com/tarantool/tarantool/issues?q=is%3Aissue+is%3Aopen+label%3A%22sql+static+types%22
[#92]: https://github.com/tarantool/tarantool-java/issues/92
[#692]: https://github.com/tarantool/tarantool/issues/692
[#3650]: https://github.com/tarantool/tarantool/issues/3650
[#3665]: https://github.com/tarantool/tarantool/issues/3665
[#3672]: https://github.com/tarantool/tarantool/issues/3672
[#3694]: https://github.com/tarantool/tarantool/issues/3694
[#3810]: https://github.com/tarantool/tarantool/issues/3810

## Links

* [JDBC API][jdbc_api].
* [JDBC Spec][jdbc_spec].

[jdbc_api]: https://docs.oracle.com/javase/8/docs/api/java/sql/package-summary.html
[jdbc_spec]: https://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html
