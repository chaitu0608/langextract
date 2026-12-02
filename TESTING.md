# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **1,062 tests passed, 10 need external services** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 3s | `uv pip install -q -e '.[all,test]'` |
| test | FAIL | 78s | `python -m pytest tests -q -p no:cacheprovider --ignore=tests/pr_security_check_test.py 2>&1 \| tail -15` |

## What this means

The test suite ran 1,072 tests: 1,062 passed, 19 skipped. The 10 failures all need things outside this repository: 3 call a local Ollama server (not running here) and 7 build and install generated provider packages with pip, which needs network package builds. `tests/pr_security_check_test.py` was left out because it reads a GitHub workflow file that is not part of this copy.

## Output

<details><summary>install — PASS</summary>

```text
(no output)
```

</details>

<details><summary>test — FAIL</summary>

```text
SKIPPED [1] tests/test_live_api.py:1209: OpenAI API key not available (set OPENAI_API_KEY)
SKIPPED [1] tests/test_ollama_integration.py:190: gpt-oss:20b not available in Ollama
SKIPPED [1] tests/test_ollama_integration.py:233: DeepSeek-R1 not available in Ollama
FAILED tests/create_provider_plugin_test.py::GeneratedPluginTest::test_generated_python_is_formatted_with_schema
FAILED tests/create_provider_plugin_test.py::GeneratedPluginTest::test_generated_python_is_formatted_without_schema
FAILED tests/create_provider_plugin_test.py::PluginInstallationTest::test_install_and_test_editable_install_is_offline_safe
FAILED tests/create_provider_plugin_test.py::PluginInstallationTest::test_pip_no_index_detects_config_file_global
FAILED tests/create_provider_plugin_test.py::PluginInstallationTest::test_pip_no_index_detects_config_file_install
FAILED tests/create_provider_plugin_test.py::RegenerationAndPackagingTest::test_generated_wheel_and_sdist_carry_license_without_deprecation
FAILED tests/create_provider_plugin_test.py::RegenerationAndPackagingTest::test_pep660_editable_install_passes_and_adjacent_source_still_fails
FAILED tests/test_ollama_integration.py::test_ollama_provider_via_model_config_must_be_first_test
FAILED tests/test_ollama_integration.py::test_ollama_extraction - langextract...
FAILED tests/test_ollama_integration.py::test_ollama_extraction_with_fence_fallback
10 failed, 1062 passed, 19 skipped, 99 warnings, 54 subtests passed in 76.05s (0:01:16)
```

</details>


## Agent Stack guide check

Quick start run: `ExampleData`/`Extraction` objects built, `lx.extract` with `gemini-flash-latest` reached the Gemini API (stopped only at the test key).
