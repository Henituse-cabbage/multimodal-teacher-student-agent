# multimodal-teacher-student-agent
Multimodal AI agent with a small student model, big teacher model, and shared prompt memory.

## Overview

This project explores how a small multimodal language model can improve its reasoning and problem-solving capabilities through interaction with a stronger teacher 
model. The main idea is to make a small model receive feedback on its solution of a problem containing an image and a textual question from the large model in a 
format of a teacher’s revision. Then the student solves the problem again considering the feedback.

The system uses Qwen2.5-VL-3B-Instruct as the student model and Gemini3.5-flash-lite as the teacher model. The interface is a web page that allows users to upload an 
image, add a question, and receive a dialog of two models with the number of iterations decided by the user with a maximum of 6.

An additional focus is the development of a shared prompt memory mechanism. The system analyzes previous interactions, identifies problem types, and proposes prompt 
improvements based on the teacher's feedback. These improvements are stored as suggestions and reviewed before being incorporated into the active prompt memory. The 
memory in the format of a dictionary is then used by the student model to solve similar problems.

The overall goal is to investigate whether structured teacher feedback and accumulated prompt knowledge can help smaller multimodal models perform visual reasoning 
tasks more effectively.

## Features

### 1. Multimodal Question Answering
- Accepts image-based questions through an interactive Gradio interface.
- Uses Qwen2.5-VL-3B-Instruct to interpret visual information and generate answers.
- Retrieves relevant instructions from shared prompt memory before generating an answer.

### 2. Teacher–Student Interaction
- Uses Gemini as a teacher model to evaluate student responses.
- Supports iterative dialogue between Qwen and Gemini.
- Allows the student to revise its answers based on teacher feedback.

### 3. Adaptive Prompt Memory
- Analyzes completed dialogues to identify problem types.
- Generates targeted prompt improvement suggestions.
- Stores suggestions in Supabase for later review.
- Makes approved prompts available to all users.

### 4. Dialogue and Analysis Visualization
- Displays the teacher–student interaction.
- Presents the teacher's dialogue analysis.
- Shows proposed prompt improvements and the current prompt memory.
