import java.util.*;

public class Main {

    static int R, C, D, M;
    static char[][] grid;

    static int start, target;
    static int[] pow5;

    // Directions: Up, Down, Left, Right
    static int[] dr = {-1, 1, 0, 0};
    static int[] dc = {0, 0, -1, 1};

    static class State {
        int player, echo;
        int gates;
        int history;
        int phase;
        int moves;

        State(int player, int echo, int gates, int history,
             int phase, int moves) {
            this.player = player;
            this.echo = echo;
            this.gates = gates;
            this.history = history;
            this.phase = phase;
            this.moves = moves;
        }
    }

    static boolean trapActive(int phase) {
        // Turns 1-2 inactive, 3-5 active, 6-8 inactive...
        return phase == 2 || phase == 3 || phase == 4;
    }

    static int switchBit(char ch) {
        if (ch == 'a') return 1;
        if (ch == 'b') return 2;
        if (ch == 'c') return 4;
        return 0;
    }

    static int gateBit(char ch) {
        if (ch == 'A') return 1;
        if (ch == 'B') return 2;
        if (ch == 'C') return 4;
        return 0;
    }

    static boolean isValidCell(int pos, int gates, boolean activeTrap) {
        char ch = grid[pos / C][pos % C];

        if (ch == '#') return false;

        int bit = gateBit(ch);

        // Gate is closed if its corresponding bit is OFF.
        if (bit != 0 && (gates & bit) == 0)
            return false;

        if (ch == '!' && activeTrap)
            return false;

        return true;
    }

    static int toggleSwitch(int pos, int gates) {
        char ch = grid[pos / C][pos % C];
        return gates ^ switchBit(ch);
    }

    static String getKey(State s) {
        return s.player + "," + s.echo + "," +
               s.gates + "," + s.history + "," + s.phase;
    }

    static int bfs() {

        Queue<State> q = new ArrayDeque<>();
        HashSet<String> visited = new HashSet<>();

        // History initialized with D sentinel values (4).
        int initialHistory = 0;

        for (int i = 0; i < D; i++)
            initialHistory = initialHistory * 5 + 4;

        State initial = new State(
                start, start, 0,
                initialHistory, 0, 0
        );

        q.offer(initial);
        visited.add(getKey(initial));

        while (!q.isEmpty()) {

            State cur = q.poll();

            if (cur.moves == M)
                continue;

            int nextPhase = (cur.phase + 1) % 6;

            // Turn numbering starts from 1.
            boolean activeTrap = trapActive(nextPhase);

            for (int dir = 0; dir < 4; dir++) {

                int nr = cur.player / C + dr[dir];
                int nc = cur.player % C + dc[dir];

                // Player moves one cell.
                if (nr < 0 || nr >= R || nc < 0 || nc >= C)
                    continue;

                int newPlayer = nr * C + nc;

                // Player cannot enter wall, closed gate or active trap.
                if (!isValidCell(newPlayer, cur.gates, activeTrap))
                    continue;

                // Player cannot enter echo's current position.
                if (newPlayer == cur.echo)
                    continue;

                int newGates = toggleSwitch(newPlayer, cur.gates);

                // Extract oldest movement from history.
                int oldest = cur.history / pow5[D - 1];

                // Shift history and add current movement.
                int newHistory =
                        (cur.history % pow5[D - 1]) * 5 + dir;

                int newEcho = cur.echo;

                // Echo moves only after D moves have been recorded.
                if (oldest != 4) {

                    int er = cur.echo / C + dr[oldest];
                    int ec = cur.echo % C + dc[oldest];

                    if (er < 0 || er >= R || ec < 0 || ec >= C)
                        continue;

                    int candidateEcho = er * C + ec;

                    // Echo cannot enter player position.
                    if (candidateEcho == newPlayer)
                        continue;

                    // Echo movement is checked after player's switch toggles.
                    if (!isValidCell(candidateEcho, newGates, activeTrap))
                        continue;

                    newEcho = candidateEcho;

                    // Echo also activates switches.
                    newGates = toggleSwitch(newEcho, newGates);
                }

                // Reaching target after a valid turn.
                if (newPlayer == target)
                    return cur.moves + 1;

                State next = new State(
                        newPlayer,
                        newEcho,
                        newGates,
                        newHistory,
                        nextPhase,
                        cur.moves + 1
                );

                String key = getKey(next);

                if (visited.add(key)) {
                    q.offer(next);
                }
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        R = sc.nextInt();
        C = sc.nextInt();
        D = sc.nextInt();
        M = sc.nextInt();

        grid = new char[R][C];

        for (int i = 0; i < R; i++) {
            for (int j = 0; j < C; j++) {
                grid[i][j] = sc.next().charAt(0);

                if (grid[i][j] == 'S')
                    start = i * C + j;

                if (grid[i][j] == 'T')
                    target = i * C + j;
            }
        }

        pow5 = new int[D + 1];
        pow5[0] = 1;

        for (int i = 1; i <= D; i++)
            pow5[i] = pow5[i - 1] * 5;

        System.out.println(bfs());

        sc.close();
    }
}
