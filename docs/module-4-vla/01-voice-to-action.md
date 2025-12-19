# Chapter 1: Voice-to-Action: Using OpenAI Whisper for Robotic Voice Commands

## Introduction

In the realm of robotics, enabling machines to understand and respond to human voice commands is a pivotal step towards more intuitive and natural human-robot interaction. This chapter introduces the concept of "Voice-to-Action," a process that transforms spoken language into actionable instructions for robots. We will explore how OpenAI's Whisper model, a powerful automatic speech recognition (ASR) system, can be leveraged to accurately transcribe human speech, forming the crucial first link in a Vision-Language-Action (VLA) pipeline for robotic control.

## The Role of Automatic Speech Recognition (ASR) in Robotics

At its core, Voice-to-Action relies on ASR technology to convert audio signals into text. For robots, this text then serves as input for higher-level cognitive processes, such such as planning and decision-making, which ultimately lead to physical actions.

Key benefits of integrating ASR:
-   **Natural Interface**: Users can interact with robots using spoken language, similar to how they interact with other humans.
-   **Accessibility**: Provides an alternative control method, potentially benefiting users with mobility impairments.
-   **Hands-Free Operation**: Essential in scenarios where a human operator's hands are occupied.

## OpenAI Whisper: A Powerful ASR Model

OpenAI Whisper is a general-purpose ASR model trained on a vast dataset of audio and text, making it highly robust to various accents, background noise, and technical language. For our educational context, we will focus on using the **Tiny/Base models** of Whisper. These smaller models offer a balance between performance and computational requirements, making them accessible for students to run on typical development hardware without needing high-end GPUs.

### Why Tiny/Base Models?

-   **Accessibility**: Lower computational demand ensures a broader range of students can experiment with the examples.
-   **Faster Inference**: Quicker transcription times for shorter commands, providing a more responsive learning experience.
-   **Ease of Use**: Simpler setup and fewer dependencies, streamlining the initial learning curve.

While larger Whisper models offer higher accuracy, especially in challenging audio environments, the Tiny/Base models are perfectly suitable for demonstrating the core principles of Voice-to-Action in an educational setting.

## Implementing Voice-to-Action with Whisper

To integrate Whisper into a robotic control system, the general workflow involves:

1.  **Audio Capture**: Recording human speech using a microphone.
2.  **Audio Pre-processing**: Preparing the audio for the Whisper model (e.g., format conversion, noise reduction).
3.  **Transcription**: Feeding the pre-processed audio to the Whisper model to get a text output.
4.  **Command Parsing**: Interpreting the transcribed text to extract meaningful robotic commands.

### Code Example: Transcribing with Whisper

The `whisper_transcription.py` script demonstrates how to use the OpenAI API to transcribe an audio file. This script expects an audio file path and will output the transcribed text.

```python
# assets/module-4-vla/whisper-example/whisper_transcription.py
import openai
import argparse
import os

def transcribe_audio(audio_file_path: str, model_name: str = "base"):
    """
    Transcribes an audio file using OpenAI's Whisper model.

    Args:
        audio_file_path: Path to the audio file to transcribe.
        model_name: The name of the Whisper model to use (e.g., "tiny", "base", "small").
                    Defaults to "base" for accessibility in educational settings.

    Returns:
        The transcribed text as a string.
    """
    if not os.path.exists(audio_file_path):
        raise FileNotFoundError(f"Audio file not found at: {audio_file_path}")

    try:
        with open(audio_file_path, "rb") as audio_file:
            transcript = openai.audio.transcriptions.create(
                model=f"whisper-1", # The Whisper API uses "whisper-1" regardless of local model size
                file=audio_file,
                response_format="text"
            )
        return transcript
    except openai.OpenAIError as e:
        print(f"Error during transcription: {e}")
        return None
    except Exception as e:
        print(f"An unexpected error occurred: {e}")
        return None

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Transcribe an audio file using OpenAI Whisper.")
    parser.add_argument("--audio_file", required=True, help="Path to the audio file (e.g., .mp3, .wav).")
    parser.add_argument("--model", default="base", help="Whisper model to use (e.g., 'tiny', 'base', 'small'). Note: API uses 'whisper-1'.")
    args = parser.parse_args()

    if not os.getenv("OPENAI_API_KEY"):
        print("Error: OPENAI_API_KEY environment variable not set.")
        print("Please set your OpenAI API key before running this script.")
        exit(1)

    print(f"Transcribing '{args.audio_file}' using Whisper model '{args.model}'...")
    transcribed_text = transcribe_audio(args.audio_file, args.model)

    if transcribed_text:
        print("\n--- Transcription Result ---")
        print(transcribed_text)
    else:
        print("\nTranscription failed.")
```

## Running the Whisper Example

To run the Whisper transcription example, follow these steps:

1.  **Activate the Python Virtual Environment**:
    Navigate to the module's asset directory and activate the virtual environment created in Phase 1:
    ```bash
    cd assets/module-4-vla/
    ./venv/Scripts/activate # On Windows PowerShell
    # source venv/bin/activate # On Linux/macOS or Git Bash
    ```
    Once activated, your terminal prompt should show `(venv)`.

2.  **Install Example-Specific Dependencies**:
    Navigate to the `whisper-example` directory and install the dependencies listed in `requirements.txt`:
    ```bash
    cd whisper-example
    pip install -r requirements.txt
    ```

3.  **Set Your OpenAI API Key**:
    The script requires your OpenAI API key. Set it as an environment variable:
    ```bash
    # On Windows PowerShell
    $env:OPENAI_API_KEY="your_openai_api_key_here"
    # On Linux/macOS or Git Bash
    export OPENAI_API_KEY="your_openai_api_key_here"
    ```
    Replace `"your_openai_api_key_here"` with your actual API key.

4.  **Prepare an Audio File**:
    You will need an audio file (e.g., `.wav`, `.mp3`) containing spoken words. For testing, you can record your own or use a sample.

5.  **Run the Transcription Script**:
    Execute the Python script, providing the path to your audio file:
    ```bash
    python whisper_transcription.py --audio_file "path/to/your/audio_file.wav" --model "base"
    ```
    The `--model` argument is informational for the script's print statements; the actual API call uses `"whisper-1"`.

    The transcribed text will be printed to your console.

## Conclusion

This chapter has introduced the fundamental concepts of Voice-to-Action and highlighted the role of OpenAI Whisper in transcribing human speech for robotic applications. By focusing on the accessible Tiny/Base Whisper models, we aim to provide students with a practical and reproducible foundation for building intelligent, voice-controlled robotic systems. The subsequent chapters will build upon this foundation, integrating cognitive planning and a full autonomous humanoid pipeline.
