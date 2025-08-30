# Flash-Card-Quiz-App
import React, { useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

export default function FlashcardApp() {
  const [flashcards, setFlashcards] = useState([
    { question: "What is the capital of France?", answer: "Paris" },
    { question: "What is 2 + 2?", answer: "4" },
    { question: "Who wrote Hamlet?", answer: "William Shakespeare" },
  ]);

  const [currentIndex, setCurrentIndex] = useState(0);
  const [showAnswer, setShowAnswer] = useState(false);
  const [newQuestion, setNewQuestion] = useState("");
  const [newAnswer, setNewAnswer] = useState("");

  const handleNext = () => {
    setShowAnswer(false);
    setCurrentIndex((prev) => (prev + 1) % flashcards.length);
  };

  const handlePrevious = () => {
    setShowAnswer(false);
    setCurrentIndex((prev) => (prev - 1 + flashcards.length) % flashcards.length);
  };

  const handleAdd = () => {
    if (newQuestion.trim() && newAnswer.trim()) {
      setFlashcards([...flashcards, { question: newQuestion, answer: newAnswer }]);
      setNewQuestion("");
      setNewAnswer("");
    }
  };

  const handleDelete = (index) => {
    const updated = flashcards.filter((_, i) => i !== index);
    setFlashcards(updated);
    setCurrentIndex(0);
    setShowAnswer(false);
  };

  const handleEdit = (index) => {
    const updatedQuestion = prompt("Edit Question", flashcards[index].question);
    const updatedAnswer = prompt("Edit Answer", flashcards[index].answer);
    if (updatedQuestion && updatedAnswer) {
      const updatedFlashcards = [...flashcards];
      updatedFlashcards[index] = { question: updatedQuestion, answer: updatedAnswer };
      setFlashcards(updatedFlashcards);
    }
  };

  return (
    <div className="flex flex-col items-center p-6 space-y-6">
      <h1 className="text-2xl font-bold">📚 Flashcard Quiz App</h1>

      {flashcards.length > 0 ? (
        <Card className="w-96 shadow-xl p-4 text-center">
          <CardContent>
            <h2 className="text-lg font-semibold">
              {showAnswer ? flashcards[currentIndex].answer : flashcards[currentIndex].question}
            </h2>
            <div className="mt-4 flex justify-center gap-2">
              <Button onClick={() => setShowAnswer(!showAnswer)}>
                {showAnswer ? "Hide Answer" : "Show Answer"}
              </Button>
            </div>
            <div className="mt-4 flex justify-between">
              <Button onClick={handlePrevious}>Previous</Button>
              <Button onClick={handleNext}>Next</Button>
            </div>
            <div className="mt-4 flex justify-between">
              <Button variant="secondary" onClick={() => handleEdit(currentIndex)}>Edit</Button>
              <Button variant="destructive" onClick={() => handleDelete(currentIndex)}>Delete</Button>
            </div>
          </CardContent>
        </Card>
      ) : (
        <p className="text-gray-600">No flashcards available. Add a new one below!</p>
      )}

      <div className="w-96 p-4 border rounded-xl space-y-2">
        <input
          type="text"
          placeholder="Enter Question"
          value={newQuestion}
          onChange={(e) => setNewQuestion(e.target.value)}
          className="w-full border rounded p-2"
        />
        <input
          type="text"
          placeholder="Enter Answer"
          value={newAnswer}
          onChange={(e) => setNewAnswer(e.target.value)}
          className="w-full border rounded p-2"
        />
        <Button className="w-full" onClick={handleAdd}>Add Flashcard</Button>
      </div>
    </div>
  );
}