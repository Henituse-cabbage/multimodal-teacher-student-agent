# multimodal-teacher-student-agent
Multimodal AI agent with a small student model, big teacher model, and shared prompt memory.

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

