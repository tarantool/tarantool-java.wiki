## Status

### Summary

The following things are known to have issues or are not supported yet:

- Date/time values are broken in tarantool.
- BLOBs are broken in tarantool.
- Large INTEGER values cannot be inserted (broken in tarantool too).
- No callable / prepared callable statements.
- No escape syntax support.
- No batch execution.
- 75% of provided metainfo is incorrect or not verified.

This is not an exhaustive list.

### Driver type

The connector is `Type 4`-driver written in pure Java,
and uses a native network protocol to communicate with
Tarantool server.

See also:
- Chapter 9.1 in [JDBC spec][jdbc_spec].
- [Tarantool SQL Protocol][tnt_sql_proto].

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

### API support

#### Package `java.sql` summary

Interface          | Required  | Supported             | Covered               | Details
------------------ | --------- | --------------------- | --------------------- | -------------------
Connection         | 35/55     | 17/35 + 2/20          | 9/35 + 2/20           |
DatabaseMetaData   | 178/178   | 46/178                | 9/178                 |
Wrapper            | 10/12     | 10/12                 | 10/12                 | [#73][#73]
Driver             | 6/7       | 4/7                   | 2/7                   |
DriverAction*      | 1/1       | 0/1                   | 0/1                   |
ParameterMetaData  | 9/9       | 0/9                   | 0/9                   |
PreparedStatement  | 34/57     | 24/34 + 3/23          | 12/34 + 0/23          |
Ref*               | 4/4       | 0/4                   | 0/4                   |
ResultSet          | 55/192    | 45/55 + 19/137        | 18/55 + 14/137          |
ResultSetMetaData  | 20/20     | 4/20                  | 4/20                  |
RowId*             | 4/4       | 0/4                   | 0/4                   |
Savepoint*         | 2/2       | 0/2                   | 0/2                   | ; blocked
SQLData*           | 3/3       | 0/3                   | 0/3                   |
SQLInput*          | 19/28     | 0/19 + 0/9            | 0/19 + 0/9            |
SQLOutput*         | 19/28     | 0/19 + 0/9            | 0/19 + 0/9            |
Statement          | 38/49     | 15/38 + 0/11          | 15/38 + 0/11          |
Array*             | 11/11     | 0/11                  | 0/11                  | [#65][#65]; blocked
Blob*              | 11/11     | 0/11                  | 0/11                  | [#67][#67]
CallableStatement* | 25/121    | 0/25 + 0/96           | 0/25 + 0/96           | [#64][#64]
Clob*              | 13/13     | 0/13                  | 0/13                  | [#66][#66]; blocked
NClob*             | 13/13     | 0/13                  | 0/13                  | [#68][#68]; blocked
SQLType            | N/A       | N/A                   | N/A                   |
SQLXML*            | 9/9       | 0/9                   | 0/9                   | [#69][#69]; blocked
Struct*            | 3/3       | 0/3                   | 0/3                   | [#70][#70]; blocked

\* optional interface, but if it's implemented then the implementation must support all methods required.

#### interface `java.sql.Connection`

Method                                                | Required? | Supported? | Covered? | Details
----------------------------------------------------- | --------- | ---------- | -------- | -------
abort                                                 | Yes       | No         | No       | [#71][#71]
clearWarnings                                         | Yes       | Yes        | No       | dumb, but enough
close                                                 | Yes       | Yes        | Yes      |
commit                                                | Yes       | No         | No       | [#63][#63]; blocked
createStatement                                       | Yes       | Yes        | Yes      |
createStatement(type, concurrency)                    | Yes       | No         | No       | [#85][#85], [#86][#86]
createStatement(type, concurrency, holdability)       | Yes       | No         | No       | [#85][#85], [#86][#86]
getAutoCommit                                         | Yes       | No         | No       | [#63][#63]; blocked
getCatalog                                            | Yes       | Yes        | No       | dumb, but enough
getClientInfo                                         | Yes       | No         | No       | [#74][#74]
getClientInfo(name)                                   | Yes       | No         | No       | [#74][#74]
getHoldability                                        | Yes       | Yes        | Yes      |
getMetaData                                           | Yes       | Yes        | Yes      |
getSchema                                             | Yes       | Yes        | No       | dumb, but enough
getTransactionIsolation                               | Yes       | No         | No       | [#103][#103]; blocked
getWarnings                                           | Yes       | Yes        | No       | dumb, but enough
isClosed                                              | Yes       | Yes        | Yes      |
isReadOnly                                            | Yes       | Yes        | No       | dumb, but enough
isValid                                               | Yes       | No         | No       | [#75][#75]
nativeSQL                                             | Yes       | No         | No       | [#76][#76]
prepareStatement(sql)                                 | Yes       | Yes        | Yes      |
prepareStatement(sql, NO_GENERATED_KEYS)              | Yes       | No         | No       | [#78][#78]
prepareStatement(sql, type, concurrency)              | Yes       | No         | No       | [#85][#85], [#86][#86]
prepareStatement(sql, type, concurrency, holdability) | Yes       | No         | No       | [#85][#85], [#86][#86]
rollback                                              | Yes       | No         | No       | [#63][#63]; blocked
setAutoCommit                                         | Yes       | No         | No       | [#63][#63]; blocked
setCatalog                                            | Yes       | Yes        | No       | dumb, but enough
setClientInfo(properties)                             | Yes       | No         | No       | [#74][#74]
setClientInfo(name, value)                            | Yes       | No         | No       | [#74][#74]
setHoldability                                        | Yes       | Yes        | Yes      |
setReadOnly                                           | Yes       | Yes        | No       | dumb, but enough
setSchema                                             | Yes       | Yes        | No       | dumb, but enough
setTransactionIsolation                               | Yes       | No         | No       | [#103][#103]; blocked
isWrapperFor                                          | Yes       | Yes        | Yes      |
unwrap                                                | Yes       | Yes        | Yes      |
createArrayOf                                         | No        | No         | No       | [#65][#65]; blocked
createBlob                                            | No        | No         | No       | [#67][#67]
createClob                                            | No        | No         | No       | [#66][#66]; blocked
createNClob                                           | No        | No         | No       | [#68][#68]; blocked
createSQLXML                                          | No        | No         | No       | [#69][#69]; blocked
createStruct                                          | No        | No         | No       | [#70][#70]; blocked
getNetworkTimeout                                     | No        | Yes        | Yes      |
getTypeMap                                            | No        | No         | No       |
prepareCall(sql)                                      | No        | No         | No       |
prepareCall(sql, type, concurrency)                   | No        | No         | No       | [#85][#85], [#86][#86]
prepareCall(sql, type, concurrency, holdability)      | No        | No         | No       | [#85][#85], [#86][#86]
prepareStatement(sql, RETURN_GENERATED_KEYS)          | No        | No         | No       | [#77][#77]; blocked
prepareStatement(sql, columnIndexes)                  | No        | No         | No       | [#77][#77]; blocked
prepareStatement(sql, columnNames)                    | No        | No         | No       | [#77][#77]; blocked
releaseSavepoint                                      | No        | No         | No       |
rollback(savepoint)                                   | No        | No         | No       |
setNetworkTimeout                                     | No        | Yes        | Yes      |
setSavepoint                                          | No        | No         | No       |
setSavepoint(name)                                    | No        | No         | No       |
setTypeMap                                            | No        | No         | No       |

#### interface `java.sql.DatabaseMetaData`

Method                                                | Required? | Supported? | Covered? | Details
----------------------------------------------------- | --------- | ---------- | -------- | -------
allProceduresAreCallable                              | Yes       | ?          | No       | [#110][#110]
allTablesAreSelectable                                | Yes       | ?          | No       | [#110][#110]
autoCommitFailureClosesAllResultSets                  | Yes       | ?          | No       | [#112][#112]
dataDefinitionCausesTransactionCommit                 | Yes       | ?          | No       | [#112][#112]
dataDefinitionIgnoredInTransactions                   | Yes       | ?          | No       | [#112][#112]
deletesAreDetected                                    | Yes       | Yes        | No       |
doesMaxRowSizeIncludeBlobs                            | Yes       | ?          | No       | [#109][#109]
generatedKeyAlwaysReturned                            | Yes       | ?          | No       | [#112][#112]
getAttributes                                         | Yes       | Yes        | No       | dumb, but enough (until we'll add UDTs)
getBestRowIdentifier                                  | Yes       | No         | No       | [#114][#114]
getCatalogs                                           | Yes       | Yes        | No       |
getCatalogSeparator                                   | Yes       | Yes        | No       |
getCatalogTerm                                        | Yes       | No         | No       | [#105][#105]
getClientInfoProperties                               | Yes       | No         | No       | [#74][#74]
getColumnPrivileges                                   | Yes       | No         | No       | [#115][#115]
getColumns                                            | Yes       | Yes        | Yes      |
getConnection                                         | Yes       | Yes        | No       |
getCrossReference                                     | Yes       | No         | No       | [#116][#116]
getDatabaseMajorVersion                               | Yes       | No         | No       | [#106][#106]
getDatabaseMinorVersion                               | Yes       | No         | No       | [#106][#106]
getDatabaseProductName                                | Yes       | Yes        | No       | [#106][#106]
getDatabaseProductVersion                             | Yes       | Yes        | No       | [#106][#106]
getDefaultTransactionIsolation                        | Yes       | No         | No       | [#103][#103]; blocked
getDriverMajorVersion                                 | Yes       | Yes        | No       |
getDriverMinorVersion                                 | Yes       | Yes        | No       |
getDriverName                                         | Yes       | Yes        | No       |
getDriverVersion                                      | Yes       | Yes        | No       |
getExportedKeys                                       | Yes       | No         | No       | [#116][#116]
getExtraNameCharacters                                | Yes       | No         | No       | [#105][#105]
getFunctionColumns                                    | Yes       | No         | No       | [#118][#118]
getFunctions                                          | Yes       | No         | No       | [#104][#104]
getIdentifierQuoteString                              | Yes       | No         | No       | [#105][#105]
getImportedKeys                                       | Yes       | No         | No       | [#116][#116]
getIndexInfo                                          | Yes       | No         | No       | [#117][#117]
getJDBCMajorVersion                                   | Yes       | Yes        | No       | [#106][#106]
getJDBCMinorVersion                                   | Yes       | Yes        | No       | [#106][#106]
getMaxBinaryLiteralLength                             | Yes       | No         | No       | [#105][#105]
getMaxCatalogNameLength                               | Yes       | No         | No       | [#105][#105]
getMaxCharLiteralLength                               | Yes       | No         | No       | [#105][#105]
getMaxColumnNameLength                                | Yes       | No         | No       | [#105][#105]
getMaxColumnsInGroupBy                                | Yes       | No         | No       | [#109][#109]
getMaxColumnsInIndex                                  | Yes       | No         | No       | [#109][#109]
getMaxColumnsInOrderBy                                | Yes       | No         | No       | [#109][#109]
getMaxColumnsInSelect                                 | Yes       | No         | No       | [#109][#109]
getMaxColumnsInTable                                  | Yes       | No         | No       | [#109][#109]
getMaxConnections                                     | Yes       | No         | No       | [#109][#109]
getMaxCursorNameLength                                | Yes       | No         | No       | [#105][#105]
getMaxIndexLength                                     | Yes       | No         | No       | [#105][#105]
getMaxLogicalLobSize                                  | Yes       | No         | No       | [#109][#109]
getMaxProcedureNameLength                             | Yes       | No         | No       | [#105][#105]
getMaxRowSize                                         | Yes       | No         | No       | [#109][#109]
getMaxSchemaNameLength                                | Yes       | No         | No       | [#105][#105]
getMaxStatementLength                                 | Yes       | No         | No       | [#105][#105]
getMaxStatements                                      | Yes       | No         | No       | [#109][#109]
getMaxTableNameLength                                 | Yes       | No         | No       | [#105][#105]
getMaxTablesInSelect                                  | Yes       | No         | No       | [#109][#109]
getMaxUserNameLength                                  | Yes       | No         | No       | [#105][#105]
getNumericFunctions                                   | Yes       | No         | No       | [#82][#82]
getPrimaryKeys                                        | Yes       | Yes        | Yes      |
getProcedureColumns                                   | Yes       | No         | No       | [#118][#118]
getProcedures                                         | Yes       | No         | No       | [#104][#104]
getProcedureTerm                                      | Yes       | No         | No       | [#105][#105]
getPseudoColumns                                      | Yes       | Yes        | No       | dumb, but enough
getResultSetHoldability                               | Yes       | Yes        | Yes      |
getRowIdLifetime                                      | Yes       | Yes        | No       |
getSchemas()                                          | Yes       | Yes        | No       |
getSchemas(catalog, schemaPattern)                    | Yes       | Yes        | No       |
getSchemaTerm                                         | Yes       | No         | No       | [#105][#105]
getSearchStringEscape                                 | Yes       | No         | No       | [#105][#105]
getSQLKeywords                                        | Yes       | No         | No       | [#105][#105]
getSQLStateType                                       | Yes       | No         | No       | [#119][#119]
getStringFunctions                                    | Yes       | No         | No       | [#82][#82]
getSuperTables                                        | Yes       | Yes        | No       | dumb, but enough (until we'll add structured types)
getSuperTypes                                         | Yes       | Yes        | No       | dumb, but enough (until we'll add structured types)
getSystemFunctions                                    | Yes       | No         | No       | [#82][#82]
getTablePrivileges                                    | Yes       | No         | No       | [#115][#115]
getTables                                             | Yes       | Yes        | Yes      |
getTableTypes                                         | Yes       | No         | No       | [#107][#107]
getTimeDateFunctions                                  | Yes       | No         | No       | [#82][#82]
getTypeInfo                                           | Yes       | No         | No       | [#113][#113]
getUDTs                                               | Yes       | Yes        | No       | dumb, but enough
getURL                                                | Yes       | Yes        | No       |
getUserName                                           | Yes       | Yes        | No       |
getVersionColumns                                     | Yes       | Yes        | No       |
insertsAreDetected                                    | Yes       | Yes        | No       |
isCatalogAtStart                                      | Yes       | Yes        | No       |
isReadOnly                                            | Yes       | Yes        | No       | dumb, but enough
locatorsUpdateCopy                                    | Yes       | Yes        | No       |
nullPlusNonNullIsNull                                 | Yes       | Yes        | No       |
nullsAreSortedAtEnd                                   | Yes       | No         | No       | [#120][#120]
nullsAreSortedAtStart                                 | Yes       | No         | No       | [#120][#120]
nullsAreSortedHigh                                    | Yes       | No         | No       | [#120][#120]
nullsAreSortedLow                                     | Yes       | No         | No       | [#120][#120]
othersDeletesAreVisible                               | Yes       | Yes        | No       |
othersInsertsAreVisible                               | Yes       | Yes        | No       |
othersUpdatesAreVisible                               | Yes       | Yes        | No       |
ownDeletesAreVisible                                  | Yes       | Yes        | No       |
ownInsertsAreVisible                                  | Yes       | Yes        | No       |
ownUpdatesAreVisible                                  | Yes       | Yes        | No       |
storesLowerCaseIdentifiers                            | Yes       | Yes        | No       | [#105][#105]
storesLowerCaseQuotedIdentifiers                      | Yes       | Yes        | No       | [#105][#105]
storesMixedCaseIdentifiers                            | Yes       | No         | No       | [#105][#105]
storesMixedCaseQuotedIdentifiers                      | Yes       | Yes        | No       | [#105][#105]
storesUpperCaseIdentifiers                            | Yes       | No         | No       | [#105][#105]
storesUpperCaseQuotedIdentifiers                      | Yes       | Yes        | No       | [#105][#105]
supportsAlterTableWithAddColumn                       | Yes       | ?          | No       | [#108][#108]
supportsAlterTableWithDropColumn                      | Yes       | ?          | No       | [#108][#108]
supportsANSI92EntryLevelSQL                           | Yes       | ?          | No       | [#108][#108]
supportsANSI92FullSQL                                 | Yes       | ?          | No       | [#108][#108]
supportsANSI92IntermediateSQL                         | Yes       | ?          | No       | [#108][#108]
supportsBatchUpdates                                  | Yes       | ?          | No       | [#108][#108]
supportsCatalogsInDataManipulation                    | Yes       | ?          | No       | [#108][#108]
supportsCatalogsInIndexDefinitions                    | Yes       | ?          | No       | [#108][#108]
supportsCatalogsInPrivilegeDefinitions                | Yes       | ?          | No       | [#108][#108]
supportsCatalogsInProcedureCalls                      | Yes       | ?          | No       | [#108][#108]
supportsCatalogsInTableDefinitions                    | Yes       | ?          | No       | [#108][#108]
supportsColumnAliasing                                | Yes       | ?          | No       | [#108][#108]
supportsConvert                                       | Yes       | ?          | No       | [#108][#108]
supportsConvert                                       | Yes       | ?          | No       | [#108][#108]
supportsCoreSQLGrammar                                | Yes       | ?          | No       | [#108][#108]
supportsCorrelatedSubqueries                          | Yes       | ?          | No       | [#108][#108]
supportsDataDefinitionAndDataManipulationTransactions | Yes       | ?          | No       | [#108][#108]
supportsDataManipulationTransactionsOnly              | Yes       | ?          | No       | [#108][#108]
supportsDifferentTableCorrelationNames                | Yes       | ?          | No       | [#108][#108]
supportsExpressionsInOrderBy                          | Yes       | ?          | No       | [#108][#108]
supportsExtendedSQLGrammar                            | Yes       | ?          | No       | [#108][#108]
supportsFullOuterJoins                                | Yes       | ?          | No       | [#108][#108]
supportsGetGeneratedKeys                              | Yes       | ?          | No       | [#108][#108]
supportsGroupBy                                       | Yes       | ?          | No       | [#108][#108]
supportsGroupByBeyondSelect                           | Yes       | ?          | No       | [#108][#108]
supportsGroupByUnrelated                              | Yes       | ?          | No       | [#108][#108]
supportsIntegrityEnhancementFacility                  | Yes       | ?          | No       | [#108][#108]
supportsLikeEscapeClause                              | Yes       | ?          | No       | [#108][#108]
supportsLimitedOuterJoins                             | Yes       | ?          | No       | [#108][#108]
supportsMinimumSQLGrammar                             | Yes       | ?          | No       | [#108][#108]
supportsMixedCaseIdentifiers                          | Yes       | No         | No       | [#105][#105] + [#108][#108]
supportsMixedCaseQuotedIdentifiers                    | Yes       | No         | No       | [#105][#105] + [#108][#108]
supportsMultipleOpenResults                           | Yes       | ?          | No       | [#108][#108]
supportsMultipleResultSets                            | Yes       | ?          | No       | [#108][#108]
supportsMultipleTransactions                          | Yes       | ?          | No       | [#108][#108]
supportsNamedParameters                               | Yes       | ?          | No       | [#108][#108]
supportsNonNullableColumns                            | Yes       | ?          | No       | [#108][#108]
supportsOpenCursorsAcrossCommit                       | Yes       | ?          | No       | [#108][#108]
supportsOpenCursorsAcrossRollback                     | Yes       | ?          | No       | [#108][#108]
supportsOpenStatementsAcrossCommit                    | Yes       | ?          | No       | [#108][#108]
supportsOpenStatementsAcrossRollback                  | Yes       | ?          | No       | [#108][#108]
supportsOrderByUnrelated                              | Yes       | ?          | No       | [#108][#108]
supportsOuterJoins                                    | Yes       | ?          | No       | [#108][#108]
supportsPositionedDelete                              | Yes       | ?          | No       | [#108][#108]
supportsPositionedUpdate                              | Yes       | ?          | No       | [#108][#108]
supportsRefCursors                                    | Yes       | ?          | No       | [#108][#108]
supportsResultSetConcurrency                          | Yes       | ?          | No       | [#108][#108]
supportsResultSetHoldability                          | Yes       | Yes        | Yes      |
supportsResultSetType                                 | Yes       | ?          | No       | [#108][#108]
supportsSavepoints                                    | Yes       | ?          | No       | [#108][#108]
supportsSchemasInDataManipulation                     | Yes       | ?          | No       | [#108][#108]
supportsSchemasInIndexDefinitions                     | Yes       | ?          | No       | [#108][#108]
supportsSchemasInPrivilegeDefinitions                 | Yes       | ?          | No       | [#108][#108]
supportsSchemasInProcedureCalls                       | Yes       | ?          | No       | [#108][#108]
supportsSchemasInTableDefinitions                     | Yes       | ?          | No       | [#108][#108]
supportsSelectForUpdate                               | Yes       | ?          | No       | [#108][#108]
supportsStatementPooling                              | Yes       | ?          | No       | [#108][#108]
supportsStoredFunctionsUsingCallSyntax                | Yes       | No         | No       | [#82][#82] + [#108][#108]
supportsStoredProcedures                              | Yes       | No         | No       | [#82][#82] + [#108][#108]
supportsSubqueriesInComparisons                       | Yes       | ?          | No       | [#108][#108]
supportsSubqueriesInExists                            | Yes       | ?          | No       | [#108][#108]
supportsSubqueriesInIns                               | Yes       | ?          | No       | [#108][#108]
supportsSubqueriesInQuantifieds                       | Yes       | ?          | No       | [#108][#108]
supportsTableCorrelationNames                         | Yes       | ?          | No       | [#108][#108]
supportsTransactionIsolationLevel                     | Yes       | No         | No       | [#103][#103] + [#108][#108]; blocked
supportsTransactions                                  | Yes       | No         | No       | [#63][#63] + [#108][#108]; blocked
supportsUnion                                         | Yes       | ?          | No       | [#108][#108]
supportsUnionAll                                      | Yes       | ?          | No       | [#108][#108]
updatesAreDetected                                    | Yes       | Yes        | No       |
usesLocalFilePerTable                                 | Yes       | Yes        | No       |
usesLocalFiles                                        | Yes       | Yes        | No       |
isWrapperFor                                          | Yes       | No         | No       | [#73][#73]
unwrap                                                | Yes       | No         | No       | [#73][#73]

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

## Data model

Tarantool/SQL types are [going to be more strict][static_types], so tables
below will be updated to reflect current Tarantool and Tarantool/SQL types.

Mapping from Tarantool/SQL types into JDBC and Java types:

Tarantool/SQL | JDBC            | Java               | Supported? | Details
------------  | --------------- | ------------------ | ---------- | -------
FLOAT         | Types.FLOAT     | double             | No         |
DOUBLE        | Types.DOUBLE    | double             | No         |
REAL          | Types.REAL      | float              | No         |
INT           | Types.INTEGER   | BigInteger         | No         |
INTEGER       | Types.INTEGER   | BigInteger         | No         |
DECIMAL       | Types.DECIMAL   | BigDecimal         | No         |
DECIMAL(N)    | Types.DECIMAL   | BigDecimal         | No         |
DECIMAL(N, M) | Types.DECIMAL   | BigDecimal         | No         |
NUMERIC       | Types.NUMERIC   | BigDecimal         | No         |
NUMERIC(N)    | Types.NUMERIC   | BigDecimal         | No         |
NUMERIC(N, M) | Types.NUMERIC   | BigDecimal         | No         |
NUM           | Types.NUMERIC   | BigDecimal         | No         |
NUM(N)        | Types.NUMERIC   | BigDecimal         | No         |
NUM(N, M)     | Types.NUMERIC   | BigDecimal         | No         |
DATE          | Types.DATE      | java.sql.Date      | No         | blocked by [#3694][#3694]
TIME          | Types.TIME      | java.sql.Time      | No         | blocked by [#3694][#3694]
DATETIME      | N/A             | N/A                | N/A        | to be removed
TIMESTAMP     | Types.TIMESTAMP | java.sql.Timestamp | No         | blocked by [#3694][#3694]
CHAR(N)       | Types.CHAR      | String             | No         |
VARCHAR(N)    | Types.VARCHAR   | String             | No         |
TEXT          | Types.VARCHAR   | String             | No         |
BLOB          | Types.VARBINARY | byte[]             | No         | blocked by [#3650][#3650], tracked by [#45][j#45]

Mapping from Tarantool/SQL types into [Tarantool native types][native_types]
(space format / index format) and additional Tarantool/SQL constraints (for reference):

Tarantool/SQL | Tarantool native | Tarantool/SQL constraints
------------- | ---------------- | -------------------------
FLOAT         | number           | float64 for insert, native number (int+fp) for select
DOUBLE        | number           | float64 for insert, native number (int+fp) for select
REAL          | number           | float64 for insert, native number (int+fp) for select
INT           | integer          | -2^63 .. 2^63-1 for insert, native integer (-2^63 .. 2^64-1) for select; [#3810][#3810]
INTEGER       | integer          | -2^63 .. 2^63-1 for insert, native integer (-2^63 .. 2^64-1) for select; [#3810][#3810]
DECIMAL       | number           | same as REAL
DECIMAL(N)    | number           | same as REAL
DECIMAL(N, M) | number           | same as REAL
NUMERIC       | number           | same as REAL
NUMERIC(N)    | number           | same as REAL
NUMERIC(N, M) | number           | same as REAL
NUM           | number           | same as REAL
NUM(N)        | number           | same as REAL
NUM(N, M)     | number           | same as REAL
DATE          | number           | broken at all (blocked by [#3694][#3694])
TIME          | number           | broken at all (blocked by [#3694][#3694])
DATETIME      | number           | broken at all (blocked by [#3694][#3694])
CHAR(N)       | string           | native string (of any length)
VARCHAR(N)    | string           | native string (of any length)
TEXT          | string           | native string (of any length)
BLOB          | scalar           | native scalar (blocked by [#3650][#3650], tracked by [#45][j#45])

Tarantool native types, msgpack and Lua types (for reference):

Tarantool native | Msgpack                                               | Lua
---------------- | ----------------------------------------------------- | ---
integer          | nil, pos/neg fixint, int/uint 8/16/32/64              | nil/box.NULL, number, cdata(int64_t), cdata(uint64_t)
number           | nil, pos/neg fixint, int/uint 8/16/32/64, float 32/64 | nil/box.NULL, number, cdata(int64_t), cdata(uint64_t)
string           | nil, fixstr, str 8/16/32                              | nil/box.NULL, string
scalar           | all above, bin 8/16/32, bool                          | all above, bool

[native_types]: https://tarantool.io/en/doc/2.1/book/box/data_model/#indexed-field-types
[static_types]: https://github.com/tarantool/tarantool/issues?q=is%3Aissue+is%3Aopen+label%3A%22sql+static+types%22
[#3694]: https://github.com/tarantool/tarantool/issues/3694
[#3650]: https://github.com/tarantool/tarantool/issues/3650
[#3810]: https://github.com/tarantool/tarantool/issues/3810
[j#45]: https://github.com/tarantool/tarantool-java/issues/45

## Links

* [JDBC API][jdbc_api].
* [JDBC Spec][jdbc_spec].

[jdbc_api]: https://docs.oracle.com/javase/8/docs/api/java/sql/package-summary.html
[jdbc_spec]: https://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html
[tnt_sql_proto]: https://www.tarantool.io/en/doc/2.1/dev_guide/internals/sql_protocol

## Notes

Transaction and isolation level metainformation methods correctly reports now
that transactions do not supported, but they are marked as 'No' in 'Supported?'
column. This is because JDBC compliant driver must support transactions and at
least highest (serializable) isolation level, so just report that we don't
support these features does not make our driver JDBC compliant. Also we cannot
report serializable isolation level before transactions will be supported,
because the API states we must report TRANSACTION_NONE isolation level when
transactions does not supported (see DatabaseMetaData.supportsTransactions()).
