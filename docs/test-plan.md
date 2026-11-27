# Test plan

Every test case the library commits to covering, and the test function that covers it. The library is
built test-first: cases are agreed here, tests are written against them, then the implementation is
written to pass. The **Test function** column is the auditable trail — it is filled in as each test is
written, so an empty cell means the case is agreed but not yet covered.

Case IDs are stable and referenceable. Do not renumber; retire an ID rather than reuse it. Every test
function carries its case ID as its docstring, so the trail reads in both directions.

All test functions live in `src/evennia_effects_conditions/tests.py`.

Cases land here as each surface is agreed, and no code is written before they do. The architecture
is agreed in [design.md](design.md); cases arrive surface by surface as each is built, so the only
cases below are for surfaces whose behaviour has been settled to that level of detail.

Behaviour is agreed here first, before any test or code — see
[test-first-process.md](../../../design/test-first-process.md).

| Prefix | Covers |
|---|---|
| `SC` | The scaffold — the package installs and the runner runs |
| `SP` | The spec dataclasses, the three base enums a consumer subclasses, and payload validation |
| `CF` | The settings and the boot check |
| `CN` | The conditions mixin — ref counting, transition messaging, the broadcast seam |
| `EF` | The effects mixin core — apply, remove, query, the recalculate hook |
| `LC` | Lifecycles — advancing countdowns, clearing them, the wall-clock timer |
| `BK` | The break verbs — forced, silent removal on a trigger the consumer owns |
| `CL` | `clear_all_effects()` — the silent full strip for death-shaped moments |
| `PB` | `bucket_effects()` — grouping a store's payloads by their type |
| `GB` | `get_effect_buckets()` and `at_post_bucket_effects()` — a holder's payloads by type, and the seam for sources outside the store |
| `DS` | `describe_conditions()` and `describe_effects()` — what a holder has, as lines a player reads |

## Fixtures

| Fixture | Purpose |
|---|---|
| `tests/spec_stubs.py` | The consumer-shaped enums the suite's settings point at. Imports nothing but `evennia_effects_conditions.specs`, because `ready()` resolves it during `django.setup()`. Grows variant stubs as cases need them |
| `tests/raising_spec_module.py` | A consumer module that raises on import — the negative fixture for `CF-06`, kept in its own file so importing the good stubs never trips it |
| `tests/game_typeclasses.py` | The mixins on plain `DefaultObject`s — deliberately not a character, pinning that the library asks nothing of its holder's class. The stubs record their own `msg()`, `effects_broadcast()` and `at_effects_changed()` calls so cases read what arrived; `TransitionRecordingStub` records each `at_effect_transition()` call instead of delivering, for `CN-19` and `CN-21`; `RaisingHookStub` is the EF-08 unwind fixture; `ExtraSourceStub` overrides `at_post_bucket_effects()` to record what it was handed and add one payload of its own, for `GB-03` and `GB-04`. Imported inside test bodies, never named in settings |

The SP cases use no fixtures — they declare consumer-shaped enums inline, pure stdlib.

## SC — the scaffold

Not behaviour of the library, but a check that there is a library to test. It fails when the editable
install is missing, when the test settings do not name the app, or when the runner cannot find the
test module — each of which otherwise looks like "no tests ran".

| ID | Case | Test function |
|---|---|---|
| SC-01 | The package imports and reports its version | `test_sc_01_package_imports_and_reports_its_version` |

## SP — specs and the base enums

The declaration surface from [design.md](design.md) § The catalogue. A consumer subclasses the two
member-less base enums, every member's value a frozen spec. The base's `__new__` accepts exactly
the right spec class, so a malformed member fails at the `class` statement rather than surviving
until something reads it. The member's `_value_` is the spec's `key` string — the guarantee that
`MyEffects("stunned")` resolves, which is what lets game code pass raw strings everywhere.

`ConditionSpec` and `EffectSpec` are two independent dataclasses, deliberately not related by
inheritance: each base enum checks its own spec class with `isinstance`, and inheritance would make
one base silently accept the other's spec.

These cases are pure stdlib — no Evennia, no Django, no fixtures. Consumer-shaped enums are
declared inline in the tests.

| ID | Case | Test function |
|---|---|---|
| SP-01 | A member carries its spec (`member.spec`) and its value is the spec's key string | `test_sp_01_member_carries_its_spec_and_its_value_is_the_key` |
| SP-02 | Enum-by-value lookup with the raw key string resolves to the member | `test_sp_02_lookup_by_raw_key_string_resolves_to_the_member` |
| SP-03 | A `NamedEffect` member declared with anything but an `EffectSpec` — including a `ConditionSpec` — is refused at class creation | `test_sp_03_named_effect_member_refuses_anything_but_an_effect_spec` |
| SP-04 | A `Condition` member declared with anything but a `ConditionSpec` — including an `EffectSpec` — is refused at class creation | `test_sp_04_condition_member_refuses_anything_but_a_condition_spec` |
| SP-05 | Specs are frozen — assigning any field after construction raises | `test_sp_05_specs_are_frozen` |
| SP-06 | A spec's `extras` mapping is read-only on the spec | `test_sp_06_extras_mapping_is_read_only_on_the_spec` |
| SP-07 | A spec declares with only a key — every other field defaults (messages `None`, callables `None`, `lifecycle`/`condition` `None`, `extras` empty) | `test_sp_07_key_only_declaration_defaults_every_other_field` |
| SP-08 | The two base enums themselves have no members | `test_sp_08_the_base_enums_have_no_members` |
| SP-09 | Two members of one enum may not share a key — refused at the `class` statement, where Python would otherwise fold them into a silent alias | `test_sp_09_two_members_sharing_a_key_are_refused_at_declaration` |

### Payload types

A consumer declares its payload types the same way: a `PayloadType` subclass, every member's value a
`PayloadSpec` naming the type's key and the fields a payload of that type carries. The type's key is
the string a payload holds under `type`, so `MyPayloads("stat_bonus")` resolves the declaration a
payload claims.

`PayloadSpec.validate(payload)` checks one payload against its spec: a mapping, its `type` this
spec's key, its other keys exactly the declared `fields`. A refusal raises `InvalidPayloadError`
naming what is wrong. Only then does it call the spec's `at_validate(payload)`, if one was declared —
the consumer's own check on values, refusing by raising. Checking what a value *means* stays with the
consumer; the library checks shape.

`PayloadSpec.describe(payload)` answers the payload as words a player reads, by calling the spec's
`at_describe(payload)` — the consumer's wording, since what a value means is the consumer's. A spec
declared without one cannot be described, and asking raises rather than inventing words.

`PayloadSpec` is independent of the other two spec classes, for the reason given above.

| ID | Case | Test function |
|---|---|---|
| SP-10 | A `PayloadType` member carries its `PayloadSpec`, its value is the spec's key, and lookup by the raw key string resolves to the member | `test_sp_10_payload_member_carries_its_spec_and_resolves_by_key` |
| SP-11 | A `PayloadType` member declared with anything but a `PayloadSpec` — including an `EffectSpec` or `ConditionSpec` — is refused at class creation | `test_sp_11_payload_member_refuses_anything_but_a_payload_spec` |
| SP-12 | Two `PayloadType` members may not share a key — refused at the `class` statement | `test_sp_12_two_payload_members_sharing_a_key_are_refused` |
| SP-13 | The `PayloadType` base has no members | `test_sp_13_the_payload_base_enum_has_no_members` |
| SP-14 | A `PayloadSpec` is frozen, and its `fields` are snapshotted — changing the sequence the consumer passed does not change the spec | `test_sp_14_payload_spec_is_frozen_and_snapshots_its_fields` |
| SP-15 | `validate()` accepts a mapping whose `type` is the spec's key and whose other keys are exactly its `fields` — a plain dict or any other mapping | `test_sp_15_validate_accepts_a_payload_matching_its_spec` |
| SP-16 | `validate()` refuses a payload that is not a mapping | `test_sp_16_validate_refuses_a_payload_that_is_not_a_mapping` |
| SP-17 | `validate()` refuses a payload whose `type` is missing or is not this spec's key | `test_sp_17_validate_refuses_a_payload_of_another_type` |
| SP-18 | `validate()` refuses a payload missing a declared field, naming the field | `test_sp_18_validate_refuses_a_missing_field_and_names_it` |
| SP-19 | `validate()` refuses a payload carrying an undeclared field, naming the field | `test_sp_19_validate_refuses_an_undeclared_field_and_names_it` |
| SP-20 | `at_validate` is called with the payload only once the shape check passes, and not at all when it fails | `test_sp_20_at_validate_runs_only_after_the_shape_check_passes` |
| SP-21 | An exception raised by `at_validate` reaches the caller unchanged | `test_sp_21_an_at_validate_exception_reaches_the_caller_unchanged` |
| SP-22 | A `PayloadSpec` whose `fields` is a bare string is refused at declaration — `("value")` without its comma, which the snapshot would otherwise read a letter at a time | `test_sp_22_a_bare_string_fields_is_refused_at_declaration` |
| SP-23 | A `PayloadSpec` declared without `at_describe` has it `None` | `test_sp_23_at_describe_defaults_to_none` |
| SP-24 | `describe(payload)` calls `at_describe` with the payload and answers what it returns | `test_sp_24_describe_answers_at_describes_words` |
| SP-25 | `describe()` on a spec with no `at_describe` raises `NotImplementedError`, naming the payload type | `test_sp_25_describe_without_at_describe_raises` |

## CF — the settings and the boot check

Four settings, per [design.md](design.md) § The catalogue: `EFFECTS_CONDITION_ENUM`,
`EFFECTS_EFFECT_ENUM` and `EFFECTS_PAYLOAD_ENUM` name the consumer's three enum subclasses and are
required — none has a safe default, so all three are checked in `check_settings()`, called from
`AppConfig.ready()`, and the game does not start without them. A game with no payloads declares an
empty `PayloadType` subclass. `EFFECTS_LIFECYCLES` names the countdown lifecycles and defaults to
`()`; absence is never a problem, but a declared value is still validated, and the cross-checks
read it either way.

Every problem across all three settings is collected and raised as one `ImproperlyConfigured`, the
same text logged at ERROR first — a consumer with three things wrong works through a list, not a
raise-fix-raise loop. A check whose ground itself failed — a member audit on an enum that did not
load, a cross-check against a refused lifecycle declaration — is skipped rather than run against a
stand-in, so one mistake reports as one problem and not as itself plus its downstream noise.

**No aliased-member check.** The plan expected boot to catch two members folding into one, but
SP-09 refuses a duplicate key at the `class` statement, so a consumer enum that resolves at all
cannot contain an alias. Boot checks what declaration cannot see: the set against the settings, and
the sets against each other.

**No cross-enum key-uniqueness check.** The same key in both enums is the legitimate dual-system
case — see [design.md](design.md) § The catalogue.

| ID | Case | Test function |
|---|---|---|
| CF-01 | A valid configuration — both enums resolving, lifecycles declared — raises nothing | `test_cf_01_a_valid_configuration_raises_nothing` |
| CF-02 | `EFFECTS_CONDITION_ENUM` unset is refused, the problem naming the setting | `test_cf_02_condition_enum_unset_is_refused_naming_the_setting` |
| CF-03 | `EFFECTS_EFFECT_ENUM` unset is refused, the problem naming the setting | `test_cf_03_effect_enum_unset_is_refused_naming_the_setting` |
| CF-04 | Both unset produce one raise carrying both problems | `test_cf_04_both_unset_produce_one_raise_carrying_both` |
| CF-05 | A dotted path that does not resolve is refused, the original error chained as cause | `test_cf_05_an_unresolvable_path_is_refused_with_the_cause_chained` |
| CF-06 | A consumer module that raises on import is refused, that error chained as cause | `test_cf_06_a_raising_consumer_module_is_refused_with_that_error_chained` |
| CF-07 | A path resolving to something that is not a class is refused | `test_cf_07_a_path_resolving_to_a_non_class_is_refused` |
| CF-08 | A class that does not subclass the right base is refused | `test_cf_08_a_class_not_subclassing_the_right_base_is_refused` |
| CF-09 | The library's own base class is refused | `test_cf_09_the_library_base_itself_is_refused` |
| CF-10 | A member whose message field is neither `str` nor `None` is refused, naming member and field | `test_cf_10_a_non_string_message_field_is_refused_naming_member_and_field` |
| CF-11 | A member whose `on_apply`/`on_remove`/`on_tick` is not callable is refused | `test_cf_11_a_non_callable_hook_is_refused` |
| CF-12 | A member whose `companion_script_key` is an empty string is refused | `test_cf_12_an_empty_companion_script_key_is_refused` |
| CF-13 | An empty consumer enum is allowed — each half of the system stands alone | `test_cf_13_an_empty_consumer_enum_is_allowed` |
| CF-14 | `EFFECTS_LIFECYCLES` as a bare string is refused (a string is a sequence of letters) | `test_cf_14_lifecycles_as_a_bare_string_is_refused` |
| CF-15 | A lifecycle entry that is not a non-empty string is refused | `test_cf_15_a_non_string_or_empty_lifecycle_entry_is_refused` |
| CF-16 | Duplicate lifecycle names are refused | `test_cf_16_duplicate_lifecycle_names_are_refused` |
| CF-17 | The reserved wall-clock name in `EFFECTS_LIFECYCLES` is refused | `test_cf_17_the_reserved_wall_clock_name_is_refused` |
| CF-18 | An effect whose `condition` names no declared condition is refused, naming both | `test_cf_18_an_effect_naming_an_undeclared_condition_is_refused` |
| CF-19 | An effect whose `lifecycle` is neither declared nor the wall clock is refused, naming both | `test_cf_19_an_effect_naming_an_undeclared_lifecycle_is_refused` |
| CF-20 | An effect on the wall-clock lifecycle passes without declaring anything | `test_cf_20_the_wall_clock_lifecycle_needs_no_declaration` |
| CF-21 | The refusal is logged to disk at ERROR carrying the same text as the exception — read back from the file, never mocked | `test_cf_21_the_refusal_is_logged_at_error_with_the_same_text` |
| CF-22 | The accessors return the resolved classes and the declared lifecycles; lifecycles default to `()` | `test_cf_22_the_accessors_return_the_resolved_values` |
| CF-23 | A member whose `on_pre_apply_new` is not callable is refused | `test_cf_23_a_non_callable_pre_apply_new_is_refused` |
| CF-24 | `EFFECTS_PAYLOAD_ENUM` unset is refused, the problem naming the setting | `test_cf_24_payload_enum_unset_is_refused_naming_the_setting` |
| CF-25 | `EFFECTS_PAYLOAD_ENUM` naming a class that is not a `PayloadType` subclass is refused — the setting rides the same resolution as the other two, which CF-05 to CF-09 cover | `test_cf_25_a_payload_enum_not_subclassing_payload_type_is_refused` |
| CF-26 | A payload member whose `fields` holds an entry that is not a non-empty string, a duplicate, or `type` is refused, naming the member | `test_cf_26_a_bad_payload_field_entry_is_refused_naming_the_member` |
| CF-27 | A payload member whose `at_validate` is neither callable nor `None` is refused, naming the member | `test_cf_27_a_non_callable_at_validate_is_refused` |
| CF-28 | An empty payload enum is allowed — a game with no payloads declares one | `test_cf_28_an_empty_payload_enum_is_allowed` |
| CF-29 | `get_payload_enum()` returns the resolved class | `test_cf_29_the_payload_accessor_returns_the_resolved_class` |
| CF-30 | A payload member whose `at_describe` is neither callable nor `None` is refused, naming the member | `test_cf_30_a_non_callable_at_describe_is_refused` |

## CN — the conditions mixin

The ref-counted flag store from [design.md](design.md) § The shape. Multiple sources can make the
same thing true of an actor; the flag clears only when the last one lets go. `add_condition()`
reports the 0→1 transition, `remove_condition()` the →0 transition, and messages are delivered
only on those transitions — an increment or decrement in between is silent. Both accept a member
or a raw key string.

Messaging follows [design.md](design.md) § Messages: the spec's text, handed to one hook,
`at_effect_transition(key, transition, first, third)`, at every start and end — a condition's and an
effect's alike. Its default delivers first person to the holder (`holder.msg`) and third person through
`effects_broadcast(template)`, which formats `{name}` with the holder's key and sends to the holder's
location excluding the holder. A game overrides the hook to deliver both lines its own way, or only
`effects_broadcast` to filter the third.

**Divergence from the extracted system, for sign-off with these cases:** FCM's mixin ref-counts
any string it is handed. Here a key the catalogue does not declare is refused with `ValueError` —
the catalogue is declared and boot-validated, so an unknown key at runtime is a typo, and
ref-counting it silently would hide the typo in a flag nothing can ever read back by its right
name.

| ID | Case | Test function |
|---|---|---|
| CN-01 | Adding on 0→1 returns True; the flag reads back active with count 1; member and raw string are interchangeable | `test_cn_01_first_add_reports_the_transition_and_counts_one` |
| CN-02 | A second add returns False and increments to 2 — still active, no re-announcement | `test_cn_02_a_second_add_increments_silently` |
| CN-03 | Remove decrements; only the →0 remove returns True; removing an absent condition returns False and the count stays 0 | `test_cn_03_only_the_last_remove_reports_and_absent_removes_are_false` |
| CN-04 | An unheld condition reads back inactive with count 0 | `test_cn_04_an_unheld_condition_reads_back_inactive` |
| CN-05 | The 0→1 add delivers the spec's start messages — first person to the holder, third person through the broadcast seam; a 1→2 add delivers nothing | `test_cn_05_the_first_add_delivers_start_messages_the_second_nothing` |
| CN-06 | The →0 remove delivers the end messages; a 2→1 remove delivers nothing | `test_cn_06_the_last_remove_delivers_end_messages_earlier_ones_nothing` |
| CN-07 | A missing message field falls back to the generated default; an empty string is deliberately silent | `test_cn_07_missing_messages_fall_back_and_empty_strings_are_silent` |
| CN-08 | The default broadcast sends the formatted text to the holder's location excluding the holder, and no-ops without a location | `test_cn_08_the_default_broadcast_reaches_the_room_not_the_holder` |
| CN-09 | An `effects_broadcast` override receives the template unformatted, `{name}` intact | `test_cn_09_a_broadcast_override_receives_the_template_unformatted` |
| CN-10 | A key the catalogue does not declare is refused with `ValueError`, add and remove alike | `test_cn_10_an_undeclared_key_is_refused_add_and_remove_alike` |
| CN-11 | The store is an Evennia Attribute on the holder, written by assignment — it survives a fresh load of the object | `test_cn_11_the_store_is_a_persisted_attribute_on_the_holder` |
| CN-12 | `at_conditions_changed()` fires on the 0→1 add and the →0 remove, carrying the key and whether it is now held | `test_cn_12_the_hook_fires_on_both_transitions` |
| CN-13 | It does not fire on an increment or a decrement that leaves the flag where it was | `test_cn_13_the_hook_is_silent_between_transitions` |
| CN-14 | It fires for a condition arriving or leaving on an effect, not only for a bare add or remove | `test_cn_14_the_hook_fires_for_a_condition_on_an_effect` |
| CN-15 | It fires when `break_effect()` zeroes a condition | `test_cn_15_the_hook_fires_when_a_break_zeroes_a_condition` |
| CN-16 | It fires for each condition `clear_all_effects()` clears | `test_cn_16_the_hook_fires_for_each_condition_a_full_strip_clears` |
| CN-17 | It fires whether or not the effect carried a stat payload | `test_cn_17_the_hook_fires_whether_or_not_a_payload_was_carried` |
| CN-18 | It is a no-op on the mixin, so a consumer answering nothing is not an error | `test_cn_18_the_hook_is_a_no_op_on_the_mixin` |
| CN-19 | Every transition's lines go to `at_effect_transition(key, transition, first, third)` — a condition's 0→1 add and →0 remove, an effect's apply and removal — with `"start"` or `"end"`, and the lines after the fallback rule; an empty line arrives empty | `test_cn_19_every_transition_goes_to_the_hook` |
| CN-20 | The default `at_effect_transition` sends `first` to the holder and `third` through `effects_broadcast`, each only when it is not empty | `test_cn_20_the_default_hook_delivers_as_before` |
| CN-21 | An `at_effect_transition` override replaces the delivery: nothing reaches `holder.msg` or `effects_broadcast` from a transition | `test_cn_21_an_override_replaces_the_delivery` |

**`at_conditions_changed()` is the second consumer seam, and it is not `at_effects_changed()`.**
That one means *this actor's derived stats are now wrong*, and it is deliberately silent for an effect
carrying no stat payload — a flight buff, a water-breathing potion, a darkvision spell. This one means
*the set of things true of this actor has changed*, and it fires for all of them.

A consumer needing to react to a condition arriving or leaving has no other way to hear about it. Both
seams exist because they answer different questions: one is "rebuild the numbers", the other is "something
became true or stopped being true". An effect can fire both, either, or neither.

It fires on transitions only, which is what `CN-13` pins. A condition held by two sources and released by
one is still held, and a consumer re-checking on every increment would be asking a question whose answer
had not changed.

`CN-15` and `CN-16` are the paths that bypass the ref-count helpers today. `break_effect()` zeroes the
count by hand rather than going through `_remove_condition_raw`, so it needs the call routed or added; a
consumer whose invisibility was shattered has to hear it as readily as one whose spell expired.

`CN-18` keeps the seam free. A consumer that only wants stat rebuilds implements nothing and pays
nothing, exactly as `at_effects_changed()` is a no-op until overridden.

## EF — the effects mixin core

The named-effect records from [design.md](design.md): apply with anti-stacking, symmetric removal,
the queries, and the `at_effects_changed()` seam with its unwind guarantee. Lifecycle stepping is
`LC`; the break and clear verbs are `BK`/`CL`.

Apply sequences as: payload validation (a refusal raises) → `on_pre_apply_new` (a truthy answer
refuses) → persist the record and the condition ref → `at_effects_changed()` (unwound on a raise) →
messages → lifecycle start → `on_apply`. Removal reverses: drop the record → decrement
the ref → end messages from the record → `at_effects_changed()` → `on_remove` last, handed the
removed record. The hook fires only when the record carries an `effects` payload — a pure
condition-flag effect changes nothing the consumer's rebuild could see.

An effect-granted condition moves **silently** — the record's own messages speak, not the
condition's. The ref still counts, so a condition held by an effect and a bare grant survives the
effect's removal.

**Two divergences from the extracted system, for sign-off with these cases:**

- **Per-application `messages=` merges over the spec's messages** instead of replacing the whole
  set. FCM's replacement semantics forced its SHIELD to re-supply all four strings to override one;
  merge lets a caller override the key it means and keep the rest. An empty string still silences a
  key. Record message keys are named like the spec fields (`start_first` … `end_third`).
- **An explicit `condition=` argument is validated against the catalogue** (`ValueError` on an
  undeclared key), matching CN-10 — the source accepted any string.

**What happens when the effect is already active is the caller's to name.** `on_active` takes
`"refuse"`, `"reset"` or `"extend"`, and defaults to refusing — the behaviour every existing call
already gets. Reset puts the remaining duration back to the one being applied, so a potion drunk
with ten seconds left is good for another full minute and six drunk together are worth one minute,
not six. Extend adds to what is left, for the cases where stacking is the point, and takes an
optional `max_duration` ceiling because unbounded stacking is a stockpiling exploit rather than a
mechanic.

Neither is an apply. The effect never stopped, so no start messages are delivered, `on_apply` does
not fire, and the condition ref is left alone — it was never released. Only the clock moves, and
`extras` merge so a stronger source updates the DC or the damage it set. Both return True, which a
caller cannot tell from a fresh apply.

**`"replace"` is reset with new payloads**, for an effect whose strength changes while it runs. The
clock is reset as reset does, and the record's payloads become the `effects` passed — whatever was
stored is dropped, and `effects=None` leaves none. What the new payloads should be is the caller's to
work out: the library swaps in what it is handed and never reads a value, so an effect that grows is
one whose caller adds to the old payload before passing it. In everything else it is reset — not an
apply, silent, the condition ref untouched, `extras` merging. Because the payloads change,
`at_effects_changed()` runs as it does on apply, and a raising hook unwinds the replace.

| ID | Case | Test function |
|---|---|---|
| EF-01 | Apply records the effect — active, record readable with the documented fields, member and raw string interchangeable | `test_ef_01_apply_records_the_effect_with_the_documented_fields` |
| EF-02 | A second apply anti-stacks by default (`on_active="refuse"`): returns False and the standing record is untouched by the second call's arguments | `test_ef_02_a_second_apply_anti_stacks_and_leaves_the_record_alone` |
| EF-03 | An effect key the catalogue does not declare is refused with `ValueError` | `test_ef_03_an_undeclared_effect_key_is_refused` |
| EF-04 | Omitted `condition`/`lifecycle` auto-fill from the spec; explicit `None` suppresses the spec's value; an explicit value overrides it | `test_ef_04_spec_auto_fill_explicit_none_and_explicit_override` |
| EF-05 | An effect-granted condition is added silently — ref +1, active, none of the condition's own messages | `test_ef_05_an_effect_granted_condition_moves_silently` |
| EF-06 | A valid `effects` payload is stored verbatim — the record holds the payloads as passed | `test_ef_06_the_payload_is_stored_verbatim` |
| EF-07 | `at_effects_changed()` fires on apply and removal only when a payload exists, and at a moment the changed store is already readable | `test_ef_07_the_hook_fires_only_with_a_payload_and_after_the_store_changed` |
| EF-08 | A raising `at_effects_changed()` unwinds the apply — record gone, condition ref gone, no messages, no `on_apply` — and the exception propagates untouched | `test_ef_08_a_raising_hook_unwinds_the_apply_and_propagates` |
| EF-09 | Apply delivers the spec's start messages after the hook succeeds; an anti-stacked apply delivers nothing | `test_ef_09_apply_delivers_start_messages_and_anti_stacking_is_silent` |
| EF-10 | Per-application `messages=` merges over the spec's — the named key changes, the others keep the spec's text, and the merged set is what removal later delivers | `test_ef_10_message_overrides_merge_and_survive_to_removal` |
| EF-11 | Record extras = the spec's `extras` merged with per-application `extras`, the per-application value winning per key | `test_ef_11_record_extras_merge_spec_and_per_application` |
| EF-12 | `on_apply(target, source, duration)` fires last, with the passed source; the source is not stored on the record | `test_ef_12_on_apply_fires_last_with_the_source_which_is_not_stored` |
| EF-13 | Removal reverses everything — record gone, ref decremented, end messages from the record, `on_remove(target, record)` last with the removed record | `test_ef_13_removal_reverses_everything_and_hands_on_remove_the_record` |
| EF-14 | Removing an absent effect returns False and delivers nothing, fires nothing | `test_ef_14_removing_an_absent_effect_is_false_and_silent` |
| EF-15 | `first_active_effect(keys)` returns the first active key in iteration order, None when none are active | `test_ef_15_first_active_effect_returns_the_first_active_in_order` |
| EF-16 | An explicit `condition=` naming an undeclared key is refused with `ValueError` | `test_ef_16_an_undeclared_explicit_condition_is_refused` |
| EF-17 | Two effects coexist independently — removing one leaves the other's record and condition intact | `test_ef_17_two_effects_coexist_and_one_removal_leaves_the_other` |
| EF-18 | `duration` and `lifecycle` are stored as given; `duration=None` is a valid permanent record | `test_ef_18_duration_and_lifecycle_are_stored_as_given` |
| EF-19 | `active_effects` is a persisted Attribute on the holder — it survives a fresh load | `test_ef_19_the_record_store_is_a_persisted_attribute` |
| EF-20 | `on_active="reset"` on an active record replaces the remaining duration with the one applied, and returns True | `test_ef_20_reset_replaces_the_remaining_duration` |
| EF-21 | `on_active="extend"` on an active record adds the applied duration to what remains, and returns True | `test_ef_21_extend_adds_to_what_remains` |
| EF-22 | `on_active="extend"` with `max_duration` clips the total at the ceiling; reset and replace ignore `max_duration` | `test_ef_22_max_duration_clips_extend_and_reset_ignores_it` |
| EF-23 | Reset, extend and replace deliver no start messages and do not fire `on_apply` — the effect never stopped | `test_ef_23_readjusting_is_silent_and_does_not_fire_on_apply` |
| EF-24 | Reset, extend and replace leave the condition ref where it was: no second ref, and the condition stays active | `test_ef_24_readjusting_leaves_the_condition_ref_alone` |
| EF-25 | Per-application `extras` merge into the standing record on reset, extend and replace, so a stronger source updates what it set | `test_ef_25_extras_merge_into_the_standing_record` |
| EF-26 | Reset, extend and replace on a wall-clock record reschedule its timer, and `get_effect_remaining_seconds()` agrees with the new duration afterwards | `test_ef_26_readjusting_reschedules_the_wall_clock_timer` |
| EF-27 | Reset, extend and replace on an inactive effect apply normally — a full apply with messages and `on_apply` | `test_ef_27_readjusting_an_inactive_effect_is_a_normal_apply` |
| EF-28 | An `on_active` value that is none of the four is refused with `ValueError`, whether or not the effect is active | `test_ef_28_an_unknown_on_active_is_refused` |
| EF-29 | Against a permanent record: reset and replace give it the applied duration, extend leaves it permanent; applying `duration=None` with reset or replace makes a timed record permanent and stops its timer | `test_ef_29_readjusting_against_a_permanent_record` |
| EF-30 | `on_pre_apply_new(target, source, duration)` runs before a new application is recorded, with the passed source and duration | `test_ef_30_pre_apply_new_runs_first_with_source_and_duration` |
| EF-31 | A truthy answer refuses the application: no record, no condition ref, no `at_effects_changed()`, no messages, no lifecycle start, no `on_apply`, and the call returns False | `test_ef_31_a_truthy_answer_refuses_the_application` |
| EF-32 | A falsy answer, `None` included, lets the application go ahead as normal | `test_ef_32_a_falsy_answer_lets_the_application_go_ahead` |
| EF-33 | It does not run when the effect is already active — not on a refused second apply, not on reset, extend or replace | `test_ef_33_it_does_not_run_when_the_effect_is_active` |
| EF-34 | It runs for reset, extend and replace against an inactive effect, which are new applications (EF-27) | `test_ef_34_it_runs_for_readjusting_an_inactive_effect` |
| EF-42 | `on_active="replace"` on an active record resets the remaining duration to the one applied, swaps the record's payloads for the `effects` passed — `None` leaving none — and returns True | `test_ef_42_replace_resets_the_clock_and_swaps_the_payloads` |
| EF-43 | Replace runs `at_effects_changed()` when the old record or the new one carries a payload, at a moment the new payloads are readable; reset and extend never run it | `test_ef_43_replace_runs_the_hook_when_a_payload_is_involved` |
| EF-44 | A raising `at_effects_changed()` unwinds the replace — the record's payloads, duration and extras are as they were, its timer unmoved — and the exception propagates untouched | `test_ef_44_a_raising_hook_unwinds_the_replace` |

**`on_pre_apply_new` judges new applications only.** A consumer whose effect must not take hold in
some state — invisibility on someone mid-fight — refuses it here, before anything is recorded, and
sends its own message if it wants one. A readjustment of an active effect is not a new application
and is not judged; a hook for that is a separate field if one is ever needed.

A truthy answer refuses, the same direction as `on_tick`, where truthy ends the record. EF-32 is the
reason: a hook that sends its message and forgets to `return` answers `None`, and that has to let the
effect through rather than silently block it every time.

EF-33 and EF-34 pin where the call sits: after the already-active branch, so an active record never
reaches it and an inactive one always does, whatever `on_active` says.

### Payload validation

Every payload is checked before anything else looks at the call. The helper resolves each payload's
`type` through the payload enum and hands the payload to that member's `spec.validate()` — the
fields, then `at_validate`. It stops at the first failure: a bad payload is a bug at one call site,
and the traceback names it. Errors are not wrapped.

Validation sits beside the `on_active` check, ahead of the already-active branch, so a malformed
call is refused whatever state the effect is in.

| ID | Case | Test function |
|---|---|---|
| EF-35 | A payload that is not a mapping, carries no `type`, or carries a `type` the payload enum does not declare is refused with `InvalidPayloadError` | `test_ef_35_an_unresolvable_payload_is_refused` |
| EF-36 | A payload of a declared type is checked against that member's spec — a missing field is refused with `InvalidPayloadError` | `test_ef_36_a_declared_payload_is_checked_against_its_spec` |
| EF-37 | A refusal stops the call before anything happens — no `on_pre_apply_new`, no record, no condition ref, no `at_effects_changed()`, no messages, no timer, no `on_apply` — and the error propagates; the same holds for an exception raised by `at_validate` | `test_ef_37_a_refusal_stops_the_call_before_anything_happens` |
| EF-38 | One invalid payload among valid ones refuses the whole application | `test_ef_38_one_invalid_payload_refuses_the_whole_application` |
| EF-39 | Validation runs whether or not the effect is already active — a bad payload is refused under refuse, reset and extend | `test_ef_39_validation_runs_whether_or_not_the_effect_is_active` |

### Duration

A duration is `None` — permanent, on every lifecycle — or a whole number of 1 or more. Anything else is
a bug in the call and is refused before anything else happens, beside the `on_active` check. Zero is
refused rather than read: on the wall clock it would start no timer and stay forever, and on a
countdown it would expire on the next step, so it has no single meaning to keep.

| ID | Case | Test function |
|---|---|---|
| EF-40 | A `duration` that is neither `None` nor a whole number of 1 or more is refused with `ValueError` — `0`, a negative, a float, a string, a bool (`True` would otherwise read as 1) | `test_ef_40_a_duration_that_is_not_none_or_positive_is_refused` |
| EF-41 | The refusal comes before anything else and whether or not the effect is active — no `on_pre_apply_new`, nothing stored, and a standing record left alone under refuse, reset and extend | `test_ef_41_a_bad_duration_is_refused_before_anything_happens` |

## LC — lifecycles

The clocks from [design.md](design.md) § Two clocks and a blank. Countdowns are stepped from
outside: the consumer calls `advance_effects(name)` where its own event happens, and the library
decrements every record on that name, expiring what reaches zero — an expiry is a normal removal,
end messages and all. `clear_effects(name)` removes everything on a name at once, which is how
"combat ended" generalises; it also catches the `duration=None` records that `advance_effects()`
deliberately never touches. Both return the keys that ended, so the caller can act on what
happened.

The wall clock is the one lifecycle the library drives: applying with it and a duration creates a
one-shot persistent script on the holder that removes the effect when it fires. No ticking — one
deferred callback. The suite never waits on real time: it asserts the script's shape and invokes
its firing hook directly, which is exactly what the reactor would do.

The tick hook runs at each countdown step, before the decrement, and is handed `(target, record)`.
What a tick means is the consumer's — damage, a saving throw, a message, any combination, decided
from the record it is given. The library reads only the return: truthy ends the effect there and
then, at its full remaining duration, and falsy leaves the normal decrement.

It runs for every record on the lifecycle, `duration=None` included. A permanent is a record
nothing counts down, not one nothing happens to — a ward that acts each step and never expires on
its own is as legitimate as one that does, and whether an effect should have been declared that way
is the consumer's judgement rather than the library's. Only the decrement is skipped for it. A
truthy return still ends it, which is what makes "permanent until you escape it" expressible without
standing a large number in for infinity.

`advance_effects()` refuses the wall-clock name — two clocks may not drive one record — and
refuses an undeclared name, which is a typo by the same argument as CN-10.

A wall-clock timer is a script, so the time it has left lives outside `active_effects`.
`pause_wall_clock()` writes each running timer's seconds left into its record's `duration` and stops
the timer; `resume_wall_clock()` starts a timer from `duration` for each record that has none. The
consumer calls them where the clock should stop and start again. Neither is an apply or a removal:
the effect never ended.

| ID | Case | Test function |
|---|---|---|
| LC-01 | Advancing one lifecycle decrements only its own records — other countdowns, wall-clock and unmanaged records untouched | `test_lc_01_advance_touches_only_its_own_lifecycle` |
| LC-02 | A record reaching zero is removed as a normal removal — end messages, condition ref decremented | `test_lc_02_expiry_is_a_normal_removal` |
| LC-03 | `advance_effects()` returns exactly the keys that ended this step; survivors are not in it | `test_lc_03_the_return_names_exactly_what_ended` |
| LC-04 | A `duration=None` record on a countdown lifecycle survives every advance untouched | `test_lc_04_a_permanent_record_survives_every_advance` |
| LC-05 | A tick hook returning True ends the effect that step, without a decrement — the record ends at its full remaining duration | `test_lc_05_a_true_tick_ends_the_effect_without_a_decrement` |
| LC-06 | A tick hook returning False leaves the normal decrement; the hook is called once per advance with `(target, record)` | `test_lc_06_a_false_tick_leaves_the_normal_decrement` |
| LC-07 | The tick hook is called for `duration=None` records; only the decrement is skipped, and a truthy return ends the effect | `test_lc_07_the_tick_hook_runs_for_permanent_records` |
| LC-08 | `advance_effects()` refuses the wall-clock name and undeclared names with `ValueError` | `test_lc_08_advance_refuses_the_wall_clock_and_undeclared_names` |
| LC-09 | `clear_effects(name)` removes everything on that name — `duration=None` included — with messages, returning the removed keys; other lifecycles untouched | `test_lc_09_clear_removes_everything_on_one_lifecycle` |
| LC-10 | A wall-clock apply creates a one-shot timer script on the holder — named for the effect, interval = duration — and its firing removes the effect | `test_lc_10_a_wall_clock_apply_creates_the_one_shot_timer` |
| LC-11 | Removing a wall-clock effect stops and deletes its timer script | `test_lc_11_removal_stops_and_deletes_the_timer` |
| LC-12 | `get_effect_remaining_seconds()` counts down from the duration for a wall-clock record, and is None for other lifecycles and absent effects | `test_lc_12_remaining_seconds_counts_down_for_the_wall_clock_only` |
| LC-13 | A wall-clock apply with `duration=None` starts no timer — permanent until removed | `test_lc_13_a_wall_clock_apply_with_no_duration_starts_no_timer` |
| LC-14 | `pause_wall_clock()` writes each running wall-clock record's seconds left into its `duration` — whole seconds, rounded up, at least 1 — deletes its timer script, and returns the keys it paused | `test_lc_14_pause_writes_the_time_left_and_stops_the_timer` |
| LC-15 | Pause leaves permanent wall-clock records (`duration=None`) and every other lifecycle untouched | `test_lc_15_pause_touches_only_running_wall_clock_records` |
| LC-16 | `resume_wall_clock()` starts a timer from `duration` for each wall-clock record with a duration and no timer, returns the keys, and `get_effect_remaining_seconds()` agrees | `test_lc_16_resume_starts_a_timer_from_the_duration` |
| LC-17 | Resume leaves a record whose timer is running alone — no second timer, its clock not reset | `test_lc_17_resume_leaves_a_running_timer_alone` |
| LC-18 | Pause then resume: the time left after resume is the time left at pause | `test_lc_18_pause_then_resume_keeps_the_time_left` |
| LC-19 | A resumed timer's firing removes the effect and its record | `test_lc_19_a_resumed_timer_removes_the_effect_when_it_fires` |
| LC-20 | Neither pause nor resume sends messages, fires `at_effects_changed()` or `on_apply`, or touches condition refs | `test_lc_20_pause_and_resume_are_silent` |

## BK — the break verbs

Forced removal from [design.md](design.md) § Ending things early. `break_effect(key)` is what
"attacking shatters your invisibility" calls: it **zeroes** the condition's ref count — concealment
ends, whoever granted it — drops the record, stops the timer, fires `at_effects_changed()` where a
payload existed, and sends nothing. The caller knows what just happened and says so itself.

`break_effects(keys, excluded=())` is the plural for "this action ends these": the caller supplies
the set (game policy, kept in the consumer's repo), and the return names what actually broke, in
order, so messaging and consequences ride on the result. A key that is only a bare condition falls
back to zeroing the refs silently. Keys and exclusions accept members of either catalogue or raw
strings; a key declared in neither is refused.

**Two ported semantics that look like bugs and are not:**

- **Activity is condition-first.** An effect whose spec declares a condition counts as breakable
  while the *condition* is active, record or no record — and conversely, a record whose condition
  was independently zeroed reports False and stays. A live consequence of the no-reconciliation
  limit (design.md § Stated limits), pinned so nobody "fixes" it.
- **Forced strips skip `on_remove`.** The removal callback belongs to the normal removal path;
  `break_effect` and `clear_all_effects()` end things without it, exactly as the extracted system
  did. Stated here and in the API docs.

| ID | Case | Test function |
|---|---|---|
| BK-01 | Break zeroes a multi-source condition entirely — three grants, one break, count 0 | `test_bk_01_break_zeroes_a_multi_source_condition` |
| BK-02 | Break is silent and total — no messages either person, record gone, ref zeroed | `test_bk_02_break_is_silent_and_total` |
| BK-03 | Breaking a wall-clock effect stops and deletes its timer | `test_bk_03_break_stops_the_wall_clock_timer` |
| BK-04 | Break fires `at_effects_changed()` where a payload existed, and never `on_remove` | `test_bk_04_break_fires_the_hook_and_never_on_remove` |
| BK-05 | Condition-first activity, both directions — a bare condition breaks through its effect's key; a record whose condition was independently zeroed reports False and stays | `test_bk_05_condition_first_activity_in_both_directions` |
| BK-06 | Breaking an inactive effect returns False; an undeclared key is refused | `test_bk_06_inactive_is_false_and_undeclared_is_refused` |
| BK-07 | `break_effects` breaks the caller's set, skips `excluded` and the inactive, returns the broken keys in order — members and strings alike | `test_bk_07_break_effects_breaks_the_set_and_reports_in_order` |
| BK-08 | The bare-condition fallback zeroes silently — a condition that is no declared effect still breaks | `test_bk_08_the_bare_condition_fallback_zeroes_silently` |

## CL — the full strip

`clear_all_effects()` from [design.md](design.md) § Ending things early: every record stripped
silently, for moments where a bigger announcement carries the context — death, a remort. Bare
condition grants survive (a dwarf keeps darkvision through dying); record-contributed refs
decrement rather than zero. Wall-clock timers and spec-declared companion scripts stop — the only
place companion scripts are touched, per the ported asymmetry recorded in design.md. One
`at_effects_changed()` for the whole strip.

| ID | Case | Test function |
|---|---|---|
| CL-01 | Every record goes, across all lifecycle shapes, and the stripped keys come back | `test_cl_01_every_record_goes_and_the_keys_come_back` |
| CL-02 | The strip is silent — no messages either person | `test_cl_02_the_strip_is_silent` |
| CL-03 | Record-contributed condition refs decrement; bare grants survive | `test_cl_03_record_refs_decrement_and_bare_grants_survive` |
| CL-04 | Wall-clock timers and spec-declared companion scripts are stopped | `test_cl_04_timers_and_companion_scripts_are_stopped` |
| CL-05 | One `at_effects_changed()` for the whole strip, and no `on_remove` calls | `test_cl_05_one_hook_call_and_no_on_remove` |

## PB — bucketing payloads

`bucket_effects(records)` takes an effect store — `{key: {"effects": [...], ...}}` — and returns
`{type: [payload, ...]}`. One pass over the payloads, grouped by the `type` each carries.

It exists because a consumer with several independent things to rebuild otherwise walks the whole
store once per thing. FCM has three — stats, size, damage resistance — each reacting to the same
change and each ignoring the payload kinds it does not own. Bucketing once turns N passes into one
pass and N dictionary lookups.

**This is the library's only assumption about what is inside a payload: that it is a mapping carrying
a `type`.** The `effects` list is otherwise still opaque and still stored verbatim — nothing here
knows or cares what any type *means*, and the function behaves identically if every type string is a
random UUID. Grouping by a key is not interpreting.

| ID | Case | Test function |
|---|---|---|
| PB-01 | An empty store, and `None`, both give an empty dict | `test_pb_01_an_empty_store_gives_an_empty_dict` |
| PB-02 | One payload lands in a bucket named by its type | `test_pb_02_a_payload_lands_under_its_type` |
| PB-03 | Payloads sharing a type collect in one list, in the order met | `test_pb_03_payloads_of_one_type_collect_in_order` |
| PB-04 | Payloads of different types are held apart | `test_pb_04_different_types_are_held_apart` |
| PB-05 | Payloads are gathered across records, not just within one | `test_pb_05_payloads_are_gathered_across_records` |
| PB-06 | A record with no `effects` key, and one with an empty list, contribute nothing | `test_pb_06_a_record_without_payloads_contributes_nothing` |
| PB-07 | A payload with no `type`, or an empty one, raises `UntypedEffectError` naming the record | `test_pb_07_a_payload_with_no_type_raises` |
| PB-08 | A payload that is not a mapping raises `UntypedEffectError` naming the record | `test_pb_08_a_payload_that_is_not_a_mapping_raises` |
| PB-09 | The returned dict is plain — a missing type is absent rather than created on read | `test_pb_09_the_returned_dict_is_plain` |
| PB-10 | The payloads in a bucket are the stored objects, not copies | `test_pb_10_the_payloads_are_the_stored_objects` |

PB-03's ordering is asserted because a caller totalling contributions per type needs the answer to be
the same on every call. Which order records come out of the store is the store's business, but two
payloads within one record must not be reordered.

PB-07 and PB-08 raise rather than skipping, and the record key is in the message because knowing a
payload is malformed without knowing which of twenty records holds it is barely better than nothing.
An effect stored with nothing saying what it is cannot be acted on by any consumer, so there is no
reading of it that is recoverable — a skip would leave an effect that is applied, visible in the
store, and silently inert.

PB-09 is why it is a plain dict rather than a `defaultdict`. Several receivers read the same bucket
dict during one dispatch, and a defaultdict would have each miss insert an empty list while the
others are still reading.

PB-10 records that nothing is copied. A caller that mutates a payload it was handed is mutating the
stored record, and that is the caller's business to avoid — copying every payload on every rebuild to
defend against it would cost more than it saves.

## GB — a holder's buckets

`get_effect_buckets()` on `EffectsMixin` returns the payloads acting on the holder, grouped by type:
`bucket_effects(self.active_effects)`, passed through `at_post_bucket_effects(buckets)` and returned
as that hook gives it back.

```python
def at_post_bucket_effects(self, buckets):
    buckets = super().at_post_bucket_effects(buckets)
    # add payloads from a source the store does not hold
    return buckets
```

**The hook is the seam for payloads the store does not hold** — worn gear, an aura, the ground under
the holder. The library does not know what any such source is; it hands the buckets over and returns
what comes back. By default the hook returns them unchanged.

The library does not call `get_effect_buckets()` itself. A consumer's `at_effects_changed()` override
calls it where it would otherwise call `bucket_effects()`.

| ID | Case | Test function |
|---|---|---|
| GB-01 | A holder with nothing applied gives an empty dict | `test_gb_01_a_holder_with_nothing_applied_gives_an_empty_dict` |
| GB-02 | With the default hook, the result equals `bucket_effects(active_effects)` | `test_gb_02_the_default_hook_gives_the_stores_buckets` |
| GB-03 | An override of `at_post_bucket_effects()` is handed the store's buckets, and what it returns is what `get_effect_buckets()` returns | `test_gb_03_the_hook_is_handed_the_store_and_its_return_is_the_result` |
| GB-04 | The hook runs when the store is empty, so a source outside it still counts | `test_gb_04_the_hook_runs_when_the_store_is_empty` |

GB-04 guards the shortcut. An early return on an empty store would skip the hook, and a holder with
no effects applied would lose everything its other sources contribute.

## DS — what a holder has, as lines a player reads

`describe_conditions()` on the conditions mixin and `describe_effects()` on the effects mixin each
answer a list of lines — the shape a game's description of an actor asks of each part. Names only:
what the holder has, not how long it lasts. Each name is the catalogue member's, its underscores as
spaces and title-cased, in the order the consumer's enum declares them.

```
describe_conditions()   → ["Conditions: Darkvision, Hidden"]
describe_effects()      → ["Effects: Armored, Hasted"]
```

| ID | Case | Test function |
|---|---|---|
| DS-01 | `describe_conditions()` names every condition held, in the condition enum's order, after `"Conditions: "` and joined with `", "` | `test_ds_01_conditions_held_are_named` |
| DS-02 | A condition whose count has fallen to zero is not named | `test_ds_02_a_released_condition_is_not_named` |
| DS-03 | `describe_effects()` names every active effect, in the effect enum's order, after `"Effects: "` and joined with `", "` | `test_ds_03_active_effects_are_named` |
| DS-04 | A holder with no condition, or no effect, answers `[]` for that line | `test_ds_04_nothing_held_answers_nothing` |

## Open decisions

Deliberately without cases. A case is a commitment, so nothing becomes one until it has been
decided.

- **Decided 2026-09-14: the tick hook fires for every record on the lifecycle**, permanents
  included (the behaviour LC-07 pins). It replaces a rule decided while the hook only answered
  "did they break free", where holding it to countdowns was sound — a permanent that can be escaped
  is a countdown in disguise. Once the hook decides what an effect *does* each step, the same rule
  makes a permanent that acts inexpressible, and fails silently: the spec is accepted, the callable
  validated, and never called. Declaring a large duration in place of infinity was the workaround,
  and a magic number is not something this library should require. What a permanent effect should
  do each step is the consumer's judgement.
- **[TBD — needs discussion: does a `contrib/` ever exist?]** Candidates would be display commands
  (`effects`, `conditions`) and a reference `effects_broadcast` override. Nothing is scaffolded
  until something is decided.

Not open questions, but out of scope by ruling — see [design.md](design.md) § Out of scope:
interpreting effect payloads, convenience wrappers, policy sets, companion scripts, tables.
