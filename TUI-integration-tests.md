pytest "$ROOT/tests/tui/snapshot_tests/test_atlas.py" --collect-only -q \
| grep '::' \
| while read -r test; do
    pytest "$ROOT/$test" --snapshot-update
    sleep 1
done