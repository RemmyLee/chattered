# CLAUDE.md - AI Assistant Guide for Chattered TTS

## Project Overview

**Chattered** is a Gradio-based web interface for the Chatterbox Text-to-Speech (TTS) model by Resemble AI. It provides voice cloning capabilities and speech synthesis through an intuitive browser interface.

### Key Features
- Voice cloning from uploaded audio samples
- Voice sample management system with metadata
- Automatic text chunking for long content processing
- CUDA GPU acceleration with intelligent CPU fallback
- Adjustable emotion and variation parameters
- Real-time speech generation

### Technology Stack
- **UI Framework**: Gradio 4.0+
- **Deep Learning**: PyTorch 2.0+, TorchAudio 2.0+
- **TTS Model**: Chatterbox-TTS (ResembleAI)
- **Model Distribution**: Hugging Face Hub
- **Language**: Python 3.8+

## Repository Structure

```
chattered-gradio-tts/
├── chattered.py          # Main application (1000+ lines)
├── requirements.txt      # Python dependencies
├── README.md            # User-facing documentation
├── LICENSE              # GPL-V3 License
├── CLAUDE.md            # This file
├── voice_samples/       # Created at runtime for storing voice samples
└── .git/                # Git repository
```

### Runtime Directories (Created Automatically)
- `voice_samples/` - Stores user-uploaded voice samples with metadata JSON
- `~/.cache/chatterbox/` - Model cache directory (contains s3gen.pt, conds.pt)

## Codebase Architecture

### Main Components

#### 1. VoiceSampleManager Class (Lines 34-156)
**Purpose**: Manages voice sample storage, metadata, and CRUD operations.

**Key Methods**:
- `load_metadata()` - Loads voice_samples.json metadata file
- `save_metadata()` - Persists metadata to JSON
- `save_voice_sample(audio_data, sample_rate, label, description)` - Saves voice with sanitized filename
- `get_voice_sample_path(label)` - Retrieves file path for a voice sample
- `get_voice_sample_list()` - Returns dropdown-ready list of voice samples
- `delete_voice_sample(label)` - Removes voice sample and metadata

**Important Implementation Details**:
- Labels are sanitized using regex `r"[^\w\-_\.]"` to create safe filenames
- Metadata stored in `voice_samples/voice_samples.json`
- Filenames use pattern: `{safe_label}_{timestamp}.wav`
- Audio tensors auto-converted to proper shape (channels-first format)

#### 2. ChatterboxGradioApp Class (Lines 158-966)
**Purpose**: Main application class handling model management, TTS generation, and UI.

**Key Sections**:

##### Initialization (`__init__` - Lines 159-185)
- Device selection (CUDA/CPU)
- Directory setup (cache and voice_samples)
- VoiceSampleManager initialization
- Model loading

##### Device Management (Lines 187-201)
- `get_optimal_device()` - Tests CUDA availability with fallback
- Implements CUDA test to verify GPU functionality before selection
- Gracefully degrades to CPU if CUDA tests fail

##### Text Processing (Lines 203-279)
- `sanitize_text()` - Comprehensive text cleaning
  - Unicode normalization (NFKC)
  - Removes non-printable characters
  - Replaces smart quotes, em-dashes, zero-width spaces
  - Limits text to 5000 characters
  - Ensures text ends with punctuation
  - ASCII-only output (characters < 256)

##### Text Chunking (Lines 492-537)
- `split_text_into_chunks()` - Splits long text into manageable pieces
  - Default chunk size: 200 characters
  - Splits at sentence boundaries (`(?<=[.!?])\s+`)
  - Falls back to word-based splitting if no sentences found
  - Critical for preventing memory issues on long texts

##### Model Management (Lines 351-490)
- `check_model_exists()` - Verifies presence of s3gen.pt and conds.pt
- `download_model_with_progress()` - Downloads entire model repo from HF
- `download_individual_files()` - Fallback for individual file downloads
- `initialize_model()` - Orchestrates download and loading
- `load_model()` - Loads ChatterboxTTS with error handling

**Model Loading Strategy**:
1. Check if model files exist locally
2. If not, download from `ResembleAI/chatterbox` on Hugging Face
3. Try loading on target device (CUDA/CPU)
4. If CUDA fails, fallback to CPU
5. Validate with test generation ("Hello world.")

##### Audio Processing (Lines 629-699)
- `verify_voice_sample()` - Validates audio files (min 1s duration)
- `preprocess_audio_file()` - Normalizes audio to [-1, 1], converts stereo to mono
- `concatenate_audio_files()` - Merges multiple audio chunks with resampling

##### TTS Generation (Lines 701-826)
- `generate_tts()` - Main TTS generation method
  - Handles both uploaded audio and saved voice samples
  - Preprocesses audio for voice cloning
  - Splits text into chunks
  - Generates audio per chunk with progress
  - Concatenates chunks into final output
  - Cleans up temporary files

**Generation Parameters**:
- `exaggeration` (0.0-1.0): Emotional expression intensity
- `temperature` (0.1-1.0): Speech randomness/variation

##### UI Creation (Lines 828-955)
- `create_interface()` - Builds Gradio interface
  - Text input area (4-8 lines)
  - Emotion and Variation sliders
  - Voice selection dropdown
  - Audio upload component
  - Voice preview player
  - Save/Delete voice controls
  - Output audio player
  - Status messages

**UI Layout**:
```
[Text Input | Voice Options]
[Emotion Slider | Variation Slider | Saved Voices Dropdown]
[Generate Button | Audio Upload]
                 | [Delete Button]
                 | [Save Accordion: Name, Description, Save Button]
[Output Audio]
[Status Messages]
```

## Development Workflows

### Adding New Features

1. **Extending Voice Management**
   - Modify `VoiceSampleManager` class
   - Update metadata schema in `save_voice_sample()`
   - Ensure backward compatibility with existing voice_samples.json

2. **Adding TTS Parameters**
   - Add slider in `create_interface()` (lines 828+)
   - Pass parameter to `generate_tts()` method
   - Update `kwargs` dict in generation loop (line 768-771)
   - Ensure parameter is passed to `self.model.generate()`

3. **Modifying Text Processing**
   - Edit `sanitize_text()` for text cleaning changes
   - Adjust `split_text_into_chunks()` for different chunking strategies
   - Update `chunk_size` and `max_chunk_words` class attributes

### Testing Checklist

When making changes, verify:
- [ ] CUDA and CPU modes both work
- [ ] Voice cloning with uploaded audio works
- [ ] Voice cloning with saved voices works
- [ ] Long text (>1000 chars) generates successfully
- [ ] Text with special characters is sanitized properly
- [ ] Memory is cleared after generation (no leaks)
- [ ] Temporary files are cleaned up
- [ ] UI updates reflect state changes correctly

### Common Tasks

#### Task: Add New Audio Format Support
**Files to modify**: `chattered.py`
**Relevant sections**:
- `save_voice_sample()` - Line 60-116 (update file handling)
- `preprocess_audio_file()` - Line 664-699 (add format conversion)
- `create_interface()` - Line 881-884 (update audio upload component)

#### Task: Improve Memory Management
**Files to modify**: `chattered.py`
**Relevant sections**:
- `clear_cuda_cache()` - Line 345-349 (add more aggressive cleanup)
- `generate_tts()` - Line 701-826 (ensure temp file cleanup)
- `cleanup()` - Line 957-965 (add additional resource cleanup)

#### Task: Change Model Source
**Files to modify**: `chattered.py`
**Relevant sections**:
- `__init__()` - Line 162 (update `self.model_id`)
- `download_model_with_progress()` - Line 365-386 (update download logic)
- Verify model file names in `check_model_exists()` - Line 351-363

## Coding Conventions

### Code Style
- Class names: PascalCase (`VoiceSampleManager`, `ChatterboxGradioApp`)
- Methods: snake_case (`save_voice_sample`, `generate_tts`)
- Private methods: Not prefixed with underscore (Python convention not strictly followed)
- Constants: snake_case class attributes (`chunk_size`, `max_chunk_words`)

### Error Handling Patterns
```python
try:
    # Operation
    return success_value, "Success message"
except Exception as e:
    print(f"Error context: {e}")  # Debug logging
    return failure_value, f"Error message: {str(e)}"  # User feedback
```

### Debug Logging
- Uses `print()` statements with "DEBUG:" prefix for verbose logging
- Example: `print(f"DEBUG: Voice sample saved to: {filepath}")`
- Important for troubleshooting voice cloning and audio processing

### Gradio Update Pattern
```python
# Return Gradio component updates as gr.update()
return message, gr.update(choices=new_choices, value=new_value)
```

## Important Considerations

### Memory Management
- **Critical**: Always clear CUDA cache after operations
- Delete tensors explicitly with `del` before cache clearing
- Use `gc.collect()` in conjunction with `torch.cuda.empty_cache()`
- Temporary files must be cleaned up (see lines 797-807)

### CUDA/CPU Handling
- Device selection happens at initialization
- Model tests CUDA before committing to use it
- Automatic fallback to CPU if CUDA fails
- Generation includes fallback strategies (see `generate_with_fallbacks()` - lines 304-343)

### Text Processing Safety
- All text is sanitized before generation
- Unicode normalization prevents encoding issues
- Smart quotes and special characters are replaced
- Text length is limited to prevent memory issues
- Empty/invalid text defaults to "Hello."

### Audio Format Requirements
- Voice samples: 1+ seconds duration (no maximum)
- Mono preferred, stereo auto-converted
- Normalized to [-1, 1] range
- Sample rate preserved from original (common: 22050 Hz)

### Temporary File Management
- Uses `tempfile.NamedTemporaryFile(delete=False)`
- Manual cleanup required in finally blocks
- Temporary files created for:
  - Audio preprocessing
  - Chunk generation
  - Final concatenation

## Dependencies

### Core Dependencies (requirements.txt)
```
gradio>=4.0.0          # Web UI framework
torch>=2.0.0           # Deep learning framework
torchaudio>=2.0.0      # Audio I/O and processing
numpy>=1.21.0          # Numerical operations
pathlib                # Path handling (stdlib)
requests>=2.25.0       # HTTP requests
huggingface-hub>=0.16.0 # Model downloads
tqdm>=4.62.0           # Progress bars
chatterbox-tts         # TTS model (from HF)
```

### System Requirements
- Python 3.8+
- 4GB RAM minimum (8GB recommended)
- 2GB storage for model files
- Optional: CUDA-compatible GPU

## Environment Variables

The application sets these at runtime:
- `CUDA_LAUNCH_BLOCKING=1` - Enables CUDA debugging
- `TRANSFORMERS_CACHE` - Set to cache_dir parent
- `HF_HOME` - Set to cache_dir parent

## Git Workflow

### Branch Strategy
- Development on feature branches with pattern: `claude/claude-md-*`
- Main branch: (not specified in current config)
- Current branch: `claude/claude-md-mhzn8d2plvsdepxd-01Hzzq1ZVAo2hVDZwLhNsbfH`

### Commit Conventions
- Recent commits focus on documentation updates
- Use descriptive commit messages
- Common patterns:
  - "Update [filename]"
  - "Add [feature] functionality"
  - "Fix [issue] in [component]"

## Common Issues & Solutions

### Issue: CUDA Out of Memory
**Solution**:
- Reduce `chunk_size` (line 170)
- Reduce `max_chunk_words` (line 171)
- Ensure `clear_cuda_cache()` is called after generation
- Check for tensor leaks (missing `del` statements)

### Issue: Model Download Fails
**Solution**:
- Check internet connection
- Verify Hugging Face Hub access
- Clear cache: `rm -rf ~/.cache/chatterbox/`
- Check `download_individual_files()` fallback (line 388)

### Issue: Voice Sample Not Working
**Solution**:
- Verify audio is 1+ seconds (`verify_voice_sample()` - line 629)
- Check audio preprocessing (`preprocess_audio_file()` - line 664)
- Ensure audio is mono and normalized
- Check voice_samples.json metadata validity

### Issue: Special Characters in Text
**Solution**:
- `sanitize_text()` handles most cases (line 203)
- Extend `replacements` dict for new character types (line 228-244)
- Verify Unicode normalization is working

## API Reference

### VoiceSampleManager

```python
# Initialize
manager = VoiceSampleManager(voice_samples_dir)

# Save voice
success, message = manager.save_voice_sample(audio_data, sample_rate, "label", "description")

# Get voice path
path = manager.get_voice_sample_path("label")

# List voices
voices = manager.get_voice_sample_list()  # Returns ["None", "voice1", "voice2", ...]

# Delete voice
success, message = manager.delete_voice_sample("label")
```

### ChatterboxGradioApp

```python
# Initialize (loads model automatically)
app = ChatterboxGradioApp()

# Generate TTS
audio_path, status = app.generate_tts(
    text="Hello world",
    audio_upload=None,  # Or (sample_rate, audio_array)
    selected_voice="None",  # Or saved voice label
    exaggeration=0.5,
    temperature=0.7
)

# Create and launch interface
interface = app.create_interface()
interface.launch(server_name="0.0.0.0", server_port=7860)
```

## Testing Strategy

### Manual Testing
1. **Basic Generation**: Generate speech without voice cloning
2. **Voice Upload**: Upload audio and generate with cloning
3. **Voice Save**: Save uploaded voice and reuse
4. **Long Text**: Test with 1000+ character text
5. **Special Characters**: Test with Unicode, quotes, etc.
6. **Device Switching**: Test both CUDA and CPU modes

### Automated Testing
Currently no automated tests exist. Consider adding:
- Unit tests for `sanitize_text()`
- Unit tests for `split_text_into_chunks()`
- Integration tests for voice sample management
- End-to-end tests for TTS generation pipeline

## Performance Optimization Tips

1. **Text Chunking**: Adjust `chunk_size` based on available memory
2. **CUDA Usage**: Ensure CUDA is being used if available (check logs)
3. **Batch Processing**: Consider processing multiple chunks in parallel
4. **Cache Management**: Implement smarter cache eviction strategies
5. **Audio Concatenation**: Could be optimized to avoid loading all chunks in memory

## Future Enhancement Ideas

1. **Multiple Voice Mixing**: Blend characteristics from multiple voices
2. **Voice Presets**: Pre-loaded celebrity/character voices
3. **Real-time Streaming**: Stream audio as it generates (not wait for full completion)
4. **Batch Processing**: Process multiple texts in queue
5. **API Endpoint**: Add REST API alongside Gradio UI
6. **Voice Analytics**: Show waveform, spectrograms for voice samples
7. **Export Formats**: Support MP3, FLAC, OGG output formats
8. **SSML Support**: Add Speech Synthesis Markup Language support
9. **Voice Morphing**: Gradual transition between voices
10. **Cloud Storage**: S3/GCS integration for voice samples

## Resources

- **Chatterbox TTS Model**: https://huggingface.co/ResembleAI/chatterbox
- **Gradio Documentation**: https://gradio.app/docs
- **PyTorch Documentation**: https://pytorch.org/docs
- **TorchAudio Documentation**: https://pytorch.org/audio

## License

GPL-V3 - See LICENSE file for details.

## Contributing Guidelines

1. Test both CUDA and CPU modes
2. Ensure backward compatibility with existing voice_samples.json
3. Add debug logging for new features
4. Update this CLAUDE.md file with architectural changes
5. Handle errors gracefully with user-friendly messages
6. Clean up temporary files in all code paths
7. Validate inputs thoroughly (audio duration, text content, etc.)

---

**Last Updated**: 2025-11-15
**Repository**: chattered-gradio-tts
**Primary Contact**: See GitHub repository for maintainer information
