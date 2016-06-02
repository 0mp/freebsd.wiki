# 2016-05-30

## Print audit logs onto stdout

1. Make sure your kernel has `options AUDIT`.
2. Run `praudit /dev/auditpipe`.

Resources:
- auditpipe(4)

## Token types definitions

The token type indentifiers are defined in `/sys/bsd/bsm/audit_record.h`.

## Parsing audit logs

It is recommended to use libbsm(3).


# 2016-06-01

Let's try to learn how the `audit_events` file is generated and how to add new
events.

1. `audit_events` can be found in `contrib/openbsm/etc`.

2. According to the comments inside `audit_events` I should modify
`audit_event`, `audit_kevents.h` and `audit_uevents.h` and recompile the kernel.

 The paths are:

        contrib/openbsm/etc/audit_events
        contrib/openbsm/bsm/audit_uevents.h
        contrib/openbsm/bsm/audit_kevents.h

3. `contrib/openbsm/etc/` has sample configuration files. Nothing special.
(Source: `contrib/openbsm/README`)

4. FreeBSD seems to ignore the `audit_uevents.h` file since I cannot find it
in the `sys/bsm` directory. Actually, it doesn't seem to be an important file
to FreeBSD anyway.

## Linux Audit message fields' names

- https://github.com/linux-audit/audit-userspace/blob/56185a773fb155d1aeb27432d3c33ef1c5b605b9/lib/msg_typetab.h
- https://github.com/linux-audit/audit-userspace/blob/56185a773fb155d1aeb27432d3c33ef1c5b605b9/lib/gen_tables.c#L78-L83