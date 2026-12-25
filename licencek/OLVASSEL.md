# Felhasznált modellek és programok

| Rész | Forrás | Licenc | Változtatás |
|---|---|---|---|
| Hangmodell (`modell/hang`) | [Supertone/supertonic-3](https://huggingface.co/Supertone/supertonic-3) | BigScience Open RAIL-M (`supertonic-3-openrail-m.txt`), a hozzá tartozó kód MIT (`supertonic-kod-mit.txt`) | Módosítva, lásd lent |
| Beszédmodell (`ggml-large-v3-turbo-q5_0.bin`) | [OpenAI Whisper](https://github.com/openai/whisper), [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) | MIT (`openai-whisper.txt`, `whisper.cpp.txt`) | Nincs |
| Magyar beszédmodell (`ggml-large-v3-hu-q8_0.bin`) | [Trendency/whisper-large-v3-hu](https://huggingface.co/Trendency/whisper-large-v3-hu) | Apache 2.0 (`apache-2.0.txt`) | GGML formátumra alakítva és 8 bitesre tömörítve |
| whisper.cpp, ggml | [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | MIT (`whisper.cpp.txt`) | Nincs |
| sherpa-onnx | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Apache 2.0 (`sherpa-onnx.txt`) | Nincs |
| ONNX Runtime | [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | MIT (`onnxruntime.txt`, `onnxruntime-harmadik-felek.txt`) | Nincs |
| CUDA könyvtárak (`cudart64_12.dll`, `cublas64_12.dll`, `cublasLt64_12.dll`), csak a `Jarvis-nvidia.zip` csomagban | NVIDIA | NVIDIA CUDA EULA, A melléklet (`nvidia-cuda-eula.md`). Csak a Jarvis részeként használhatók. | Nincs |
| Térképadat | [Natural Earth](https://www.naturalearthdata.com) | Közkincs | Egyszerűsítve |
| Rust könyvtárak | crates.io | `rust-konyvtarak.txt` | Lásd ott |

## A hangmodell módosításai

A `modell/hang/valtozatok/b2` mappában lévő `vector_estimator.int8.onnx` és `hang.bin` a Supertonic 3 modell módosított változata. A modell gyári férfihangjainak keverékéből és a modell saját, gépi mintáin végzett finomhangolásból készült. A `mondatok.bin` fájlok ezzel a modellel előállított gépi beszédet tartalmaznak.

## Felhasználási korlátok

A hangmodellre és módosított változatára az Open RAIL-M licenc A mellékletének (Attachment A, Use Restrictions) korlátai érvényesek. Aki a Jarvist használja vagy továbbadja, annak is be kell tartania ezeket, és tovább kell adnia őket. A teljes szöveg a `supertonic-3-openrail-m.txt` fájlban van. A Jarvis beszéde gépi úton készül.
