#include <iostream>
#include <vector>
#include <algorithm>
#include <string>
using namespace std;

int N, Q;
vector<int> mem;

int st[201], sz[201];
bool active[201], used[201];

string output;

// Allocate new process using First Fit
void allocateNew(int id, int req) {
    for (int i = 0; i < N; ) {
        if (mem[i] != 0) {
            ++i;
            continue;
        }

        int j = i;
        while (j < N && mem[j] == 0)
            ++j;

        if (j - i >= req) {
            for (int k = i; k < i + req; ++k)
                mem[k] = id;

            st[id] = i;
            sz[id] = req;
            active[id] = true;
            used[id] = true;
            return;
        }

        i = j;
    }
}

void allocate(int id, int req) {
    if (active[id]) {
        int end = st[id] + sz[id];

        if (end + req > N)
            return;

        for (int i = end; i < end + req; ++i)
            if (mem[i] != 0)
                return;

        for (int i = end; i < end + req; ++i)
            mem[i] = id;

        sz[id] += req;
    } else {
        if (used[id])
            return;

        allocateNew(id, req);
    }
}

void freeMemory(int id, int req) {
    if (!active[id] || req > sz[id])
        return;

    int newSize = sz[id] - req;

    for (int i = st[id] + newSize;
         i < st[id] + sz[id]; ++i) {
        mem[i] = 0;
    }

    sz[id] = newSize;

    if (newSize == 0) {
        active[id] = false;
        st[id] = -1;
    }
}

void compactMemory() {
    vector<pair<int, int>> order;

    for (int id = 1; id <= 200; ++id)
        if (active[id])
            order.push_back({st[id], id});

    sort(order.begin(), order.end());

    vector<int> temp(N, 0);
    int pos = 0;

    for (auto &p : order) {
        int id = p.second;

        st[id] = pos;

        for (int j = 0; j < sz[id]; ++j)
            temp[pos++] = id;
    }

    mem.swap(temp);
}

void report() {
    int totalFree = 0;
    int largest = 0;
    int blocks = 0;

    for (int i = 0; i < N; ) {
        if (mem[i] != 0) {
            ++i;
            continue;
        }

        int j = i;

        while (j < N && mem[j] == 0)
            ++j;

        int len = j - i;

        totalFree += len;
        largest = max(largest, len);
        ++blocks;

        i = j;
    }

    if (!output.empty())
        output += '\n';

    output += to_string(totalFree) + " " +
              to_string(largest) + " " +
              to_string(blocks);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> N >> Q;

    mem.assign(N, 0);

    fill(st, st + 201, -1);
    fill(sz, sz + 201, 0);
    fill(active, active + 201, false);
    fill(used, used + 201, false);

    while (Q--) {
        string op;
        cin >> op;

        if (op == "ALLOCATE") {
            int id, req;
            cin >> id >> req;
            allocate(id, req);
        }
        else if (op == "FREE") {
            int id, req;
            cin >> id >> req;
            freeMemory(id, req);
        }
        else if (op == "COMPACT") {
            compactMemory();
        }
        else if (op == "REPORT") {
            report();
        }
    }

    cout << output;
    return 0;
}
