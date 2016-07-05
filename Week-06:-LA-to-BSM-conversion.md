# Plan

- [ ] Gather information about the Linux Audit format.
- [ ] Gather information about the BSM format
- [ ] Reimplement the library.
 - [ ] Define your own structures with persistant fields like `type` and `id`.
- [ ] Implement a basic conversion based on the text token.
- [ ] Add more sophisticated conversions with mappings.

# Logic

1. Convert the \*id fields.

        if detected *id then
            gather other *id from the event
            create the process token

# Mapping plans

## Plan 1

    tokenized_event = []
    while event_has_prioritised_records(event):
        prec = get_priorities_record(event)
        fields = extract_required_fields(event, prec)
        tokens = construct_related_tokens(prec, fields)
        append_tokens(tokenized_event, tokens)


    while event_has_records(event):
        rec = get_recrod(event)
        token = record_to_token(rec)
        append_tokens(tokenized_event, token)


