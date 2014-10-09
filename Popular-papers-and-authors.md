## Popular Authors

    grep -vi bot ~/access_logs | grep -vi spider | grep -vi slurp | grep "GET /people/" | cut --delimiter=\" -f2 | sort | uniq -c |sort | tail |  cut --delimiter=\/ -f 3 | cut --delimiter=" " -f 1 | sort

## Popular Papers

Replace above ``people'' with ``papers''