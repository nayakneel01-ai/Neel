import React, { useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { motion } from "framer-motion";

function TicTacToe() { const [board, setBoard] = useState(Array(9).fill(null)); const [xIsNext, setXIsNext] = useState(true);

const winner = calculateWinner(board);

function handleClick(i) { if (board[i] || winner) return; const newBoard = board.slice(); newBoard[i] = xIsNext ? "X" : "O"; setBoard(newBoard); setXIsNext(!xIsNext); }

function resetGame() { setBoard(Array(9).fill(null)); setXIsNext(true); }

let status; if (winner) { status = Winner: ${winner}; } else if (board.every(Boolean)) { status = "Draw Game"; } else { status = Next Player: ${xIsNext ? "X" : "O"}; }

return ( <Card className="rounded-2xl shadow-lg p-4"> <CardContent className="flex flex-col items-center gap-4"> <h2 className="text-xl font-bold">Tic Tac Toe</h2> <div className="grid grid-cols-3 gap-2"> {board.map((value, i) => ( <Button key={i} className="h-16 w-16 text-2xl" onClick={() => handleClick(i)} > {value} </Button> ))} </div> <p className="text-lg font-medium">{status}</p> <Button onClick={resetGame}>Restart</Button> </CardContent> </Card> ); }

function calculateWinner(squares) { const lines = [ [0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7], [2, 5, 8], [0, 4, 8], [2, 4, 6], ]; for (let i = 0; i < lines.length; i++) { const [a, b, c] = lines[i]; if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) { return squares[a]; } } return null; }

export default function GameWebsite() { return ( <div className="min-h-screen bg-gray-100 p-6"> <motion.h1 initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} className="text-3xl font-bold text-center mb-6" > My Game Website 🎮 </motion.h1>

<div className="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
    <TicTacToe />

    <Card className="rounded-2xl shadow-lg p-4">
      <CardContent className="flex flex-col items-center gap-3">
        <h2 className="text-xl font-bold">More Games Coming Soon</h2>
        <p className="text-center text-sm">
          You can add more games like Ludo, Quiz, or Puzzle here.
        </p>
      </CardContent>
    </Card>
  </div>
</div>

); }
