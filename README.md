# pinsight-tracecompass

TraceCompass plugin/extension development for [PInsight](https://github.com/passlab/pinsight):
new TC features for PInsight trace visualization and analysis (under development).

- `experiment/` — plugin code and TC experiment integration.
- The Python analysis scripts and TC XML/LAMI adapters formerly in `src/` now live in the
  pinsight repo under `analysis/` (imported at pinsight commit history; see passlab/pinsight).

**The files in `experiment/` predate the 2026 record format** (note of 2026-12-11).
They were written in 2024 and do not match the traces PInsight writes today: the thread
field `global_thread_num` is now `tid` (the OS thread id), the records of events carry no
`hostname`, and several events they name were renamed or removed. They are kept as they
were. The TraceCompass XML analyses that follow the current records are in the pinsight
repository, `analysis/tc/`; `analysis/tc/check_xml.py` checks an XML analysis against a
trace, and `doc/user/trace_records.md` describes the fields.

Formerly the `peam` repository (renamed; full history retained).
