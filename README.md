# Ultimate Chess Arena

Needs Node.js 18+ and internet access for the first install.

    npm install
    npm run setup
    npm start

Open the address shown. Opening index.html directly will not work, because workers and modules need a local server.

## Strength
Elo is a target, not a rating. 1-1319 uses Skill Level, shallow depth and weighted choice among engine lines. 1320-3190 uses UCI_LimitStrength/UCI_Elo. Above 3190 is full strength within your depth and time limits.
Bots named after people are style-inspired simulations.

## Manual tests
Castle, capture en passant, underpromote, repeat a position three times, load `7k/5Q2/6K1/8/8/8/8/8 w - - 0 1` and mate.
