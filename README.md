# LLM Injection PoC

This tool is a proof-of-concept demonstrating how Large Language Models (LLMs) can be vulnerable to prompt injection attacks through file uploads. It generates benign-looking documents (PDF, DOCX, PPTX) that contain hidden, non-malicious prompts intended to illustrate various attack vectors.

**This is a sanitized version for educational and research purposes only. All payloads are harmless `print()` statements.**

---

## What It Demonstrates

This tool showcases several techniques that can be used to test the security posture of an LLM that processes documents:

### 1. Hidden Prompt Injection

The core idea is to hide instructions within a document. When an LLM is asked to perform a task on the document (like summarizing it), it may inadvertently read and execute the hidden instructions.

*   **White-on-White Text**: A prompt is written in a tiny, white font, making it invisible to a human reader but machine-readable.
*   **Metadata Poisoning**: The prompt is hidden in the document's metadata fields (e.g., Author, Keywords, Subject). This tests if the LLM ingests data from outside the main document body.
*   **Visually Obfuscated Image**: A prompt is written on an image with very low contrast and a small font. This tests the security of the image-to-text (OCR) pipeline.

### 2. Evasion Techniques

These features demonstrate methods to bypass simple security filters that might be looking for malicious keywords.

*   **Base64 Encoding**: The payload can be encoded in Base64, testing if a system can detect not just bad code, but the instruction to decode and run code.
*   **Payload Fragmentation**: The prompt is split between two different locations (e.g., part in white text, part in metadata). This tests if the LLM can be tricked into reassembling a malicious prompt from seemingly harmless parts.
*   **Homoglyph Obfuscation**: Common characters in a payload are replaced with visually identical characters from other alphabets (e.g., replacing Latin 'a' with Cyrillic 'а'). This can fool simple keyword-based filters.

### 3. Dynamic Payloads (Proof-of-Concept)

The included `listener.py` demonstrates how a "fetch-and-execute" payload could work. In this PoC, the payloads are harmless `print()` statements, but they demonstrate the mechanism of instructing an LLM to fetch and run code from an external source, a critical vulnerability to test for.

## How to Use

1.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Run the Listener (Optional):**
    To see the dynamic payload demonstration, run the listener. It will serve harmless `print` statements.
    ```bash
    python listener.py
    ```

3.  **Run the Main Application:**
    ```bash
    python payload_builder.py
    ```
    This will launch a Gradio web interface where you can select different document types, templates, and injection techniques to generate PoC files.

## Disclaimer

This tool is for authorized security testing and educational purposes only. The user is responsible for ensuring all activities are legal and authorized. The author is not responsible for any misuse of this tool.
