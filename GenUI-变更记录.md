> 文档来源：仓库 [`docs/genui/changelog.md`](https://github.com/Vstory/Kelivo.F/blob/main/docs/genui/changelog.md) · 由构建脚本同步，改动请提 PR 到仓库而非直接编辑本页

# IntelligentUI release notes

Native interface inputs and limited view settings are included with chat
backups. Importing a new backup into the frozen v3 reader preserves conversations,
messages, selected revisions and the original interface source, while discarding
the additional GenUI state and search indexes. A later import of that v3 export
can reconstruct default interfaces but cannot recover the discarded overrides.
The original v5 backup retains those overrides and can be restored again.

This compatibility contract applies to backup import. It does not promise that
an older installed application can open a newer live database in place. Actual
manual compatibility evidence is recorded separately in the implementation log;
the script's existence alone is not a passing result.
