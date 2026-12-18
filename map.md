# Project Structure

```text
udacity_ms/
├── 00-introduction-in-machine-with-pytorch/
│   ├── agent/
│   │   └── agent-basic-knowledge.md
│   ├── project/
│   │   ├── done/
│   │   │   └── CIFAR-10_Image_Classifier-STARTER (2).ipynb
│   │   └── instructions/
│   │       ├── CIFAR-10_Image_Classifier-STARTER.ipynb
│   │       └── Introduction to Machine Learning with Pytorch.md
│   ├── study_files/
│   │   ├── deep-dive-1-tensors-in-pytorch.ipynb
│   │   ├── deep-dive-10-complete-pytorch-nn-mastery-guide.ipynb
│   │   ├── deep-dive-2-neural-networks-in-pytorch.ipynb
│   │   ├── deep-dive-3-training-neural-networks.ipynb
│   │   ├── deep-dive-4-fashion-mnist.ipynb
│   │   ├── deep-dive-5-inference-and-validation.ipynb
│   │   ├── deep-dive-6-saving-and-loading-models.ipynb
│   │   ├── deep-dive-7-loading-image-data.ipynb
│   │   ├── deep-dive-8-transfer-learning.ipynb
│   │   └── deep-dive-9-custom-cnn-and-inception-in-pytorch.ipynb
│   ├── udacity_files/
│   │   ├── assets/
│   │   ├── Cat_Dog_data/
│   │   ├── fc_model.py
│   │   ├── helper.py
│   │   ├── Part 1 - Tensors in PyTorch (Exercises).ipynb
│   │   ├── Part 1 - Tensors in PyTorch (Solution).ipynb
│   │   ├── Part 2 - Neural Networks in PyTorch (Exercises).ipynb
│   │   ├── Part 2 - Neural Networks in PyTorch (Solution).ipynb
│   │   ├── Part 3 - Training Neural Networks (Exercises).ipynb
│   │   ├── Part 3 - Training Neural Networks (Solution).ipynb
│   │   ├── Part 4 - Fashion-MNIST (Exercises).ipynb
│   │   ├── Part 4 - Fashion-MNIST (Solution).ipynb
│   │   ├── Part 5 - Inference and Validation (Exercises).ipynb
│   │   ├── Part 5 - Inference and Validation (Solution).ipynb
│   │   ├── Part 6 - Saving and Loading Models.ipynb
│   │   ├── Part 7 - Loading Image Data (Exercises).ipynb
│   │   ├── Part 7 - Loading Image Data (Solution).ipynb
│   │   ├── Part 8 - Transfer Learning (Exercises).ipynb
│   │   └── Part 8 - Transfer Learning (Solution).ipynb
│   └── README.md
├── 01-agentic-basics/
│   ├── agent/
│   │   └── agent-basic-knowledge.md
│   ├── project/
│   │   ├── done/
│   │   │   ├── project_lib (1).py
│   │   │   └── project_starter (2).ipynb
│   │   └── instructions/
│   │       ├── Project AgentsVille Trip Planner A Multi-Agent Travel Assistant System.md
│   │       ├── project_lib (1).py
│   │       └── project_starter (2).ipynb
│   ├── study_files/
│   │   ├── deep-dive-1-role-based-prompting.ipynb
│   │   ├── deep-dive-2-chain-of-thought-and-react.ipynb
│   │   ├── deep-dive-3-prompt-instruction-refinement.ipynb
│   │   ├── deep-dive-4-chaining-prompts.ipynb
│   │   └── deep-dive-5-llm-feedback-loops.ipynb
│   ├── udacity_files/
│   │   ├── lesson-1-role-based-prompting.ipynb
│   │   ├── lesson-2-chain-of-thought-and-react-prompting-part-i.ipynb
│   │   ├── lesson-2-chain-of-thought-and-react-prompting-part-ii.ipynb
│   │   ├── lesson-3-prompt-instruction-refinement.ipynb
│   │   ├── lesson-4-chaining-prompts-for-agentic-reasoning.ipynb
│   │   └── lesson-5-implementing-llm-feedback-loops.ipynb
│   └── README.md
├── 01-ai_engineering/
│   ├── agent/
│   │   └── agent-basic-knowledge.md
│   ├── project/
│   │   ├── done/
│   │   │   ├── system1/
│   │   │   │   ├── queues/
│   │   │   │   │   ├── auto.jsonl
│   │   │   │   │   ├── liability.jsonl
│   │   │   │   │   └── property_damage.jsonl
│   │   │   │   ├── traces/
│   │   │   │   │   ├── claim_01_kitchen_fire.jsonl
│   │   │   │   │   ├── claim_02_stolen_bike.jsonl
│   │   │   │   │   ├── claim_03_water_damage.jsonl
│   │   │   │   │   ├── claim_04_neighbor_injury.jsonl
│   │   │   │   │   ├── claim_05_auto_collision.jsonl
│   │   │   │   │   ├── claim_06_low_confidence_escalation.jsonl
│   │   │   │   │   ├── claim_07_tree_falls_on_car.jsonl
│   │   │   │   │   └── claim_08_minor_porch_damage.jsonl
│   │   │   │   ├── escalations.jsonl
│   │   │   │   ├── pytest.log
│   │   │   │   ├── run.log
│   │   │   │   └── summary.md
│   │   │   ├── system2/
│   │   │   │   ├── budget.json
│   │   │   │   ├── context.md
│   │   │   │   ├── eval.jsonl
│   │   │   │   ├── eval_control.jsonl
│   │   │   │   ├── pytest.log
│   │   │   │   └── run.log
│   │   │   ├── system3/
│   │   │   │   ├── config_snapshot/
│   │   │   │   │   └── CLAUDE.md
│   │   │   │   ├── claude_structure.txt
│   │   │   │   ├── pytest.log
│   │   │   │   └── validator.log
│   │   │   ├── system4/
│   │   │   │   ├── hot_state.json
│   │   │   │   ├── pytest.log
│   │   │   │   ├── shift_run.log
│   │   │   │   └── shift_scratchpad.jsonl
│   │   │   ├── README.md
│   │   │   └── reflection-brief.md
│   │   └── instructions/
│   │       ├── projects/
│   │       │   ├── Build a Claims Intake Agent with a stop_reason-Driven Loop/
│   │       │   │   └── exercises/
│   │       │   │       ├── 01-loop/
│   │       │   │       │   ├── solution/
│   │       │   │       │   │   ├── claims_intake/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── __main__.py
│   │       │   │       │   │   │   ├── budget.py
│   │       │   │       │   │   │   ├── client.py
│   │       │   │       │   │   │   ├── loop.py
│   │       │   │       │   │   │   ├── pricing.py
│   │       │   │       │   │   │   ├── run.py
│   │       │   │       │   │   │   ├── session.py
│   │       │   │       │   │   │   ├── system_prompt.py
│   │       │   │       │   │   │   ├── tools.py
│   │       │   │       │   │   │   └── tracer.py
│   │       │   │       │   │   ├── fixtures/
│   │       │   │       │   │   │   └── claims/
│   │       │   │       │   │   │       ├── claim_01_kitchen_fire.json
│   │       │   │       │   │   │       ├── claim_02_stolen_bike.json
│   │       │   │       │   │   │       ├── claim_03_water_damage.json
│   │       │   │       │   │   │       ├── claim_04_neighbor_injury.json
│   │       │   │       │   │   │       ├── claim_05_auto_collision.json
│   │       │   │       │   │   │       ├── claim_06_low_confidence_escalation.json
│   │       │   │       │   │   │       ├── claim_07_tree_falls_on_car.json
│   │       │   │       │   │   │       └── claim_08_minor_porch_damage.json
│   │       │   │       │   │   ├── tests/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── fakes.py
│   │       │   │       │   │   │   ├── test_antipatterns.py
│   │       │   │       │   │   │   ├── test_fixtures.py
│   │       │   │       │   │   │   ├── test_loop.py
│   │       │   │       │   │   │   └── test_tools.py
│   │       │   │       │   │   └── pyproject.toml
│   │       │   │       │   ├── starter/
│   │       │   │       │   │   ├── claims_intake/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── __main__.py
│   │       │   │       │   │   │   ├── budget.py
│   │       │   │       │   │   │   ├── client.py
│   │       │   │       │   │   │   ├── loop.py
│   │       │   │       │   │   │   ├── pricing.py
│   │       │   │       │   │   │   ├── run.py
│   │       │   │       │   │   │   ├── session.py
│   │       │   │       │   │   │   ├── system_prompt.py
│   │       │   │       │   │   │   ├── tools.py
│   │       │   │       │   │   │   └── tracer.py
│   │       │   │       │   │   ├── fixtures/
│   │       │   │       │   │   │   └── claims/
│   │       │   │       │   │   │       ├── claim_01_kitchen_fire.json
│   │       │   │       │   │   │       ├── claim_02_stolen_bike.json
│   │       │   │       │   │   │       ├── claim_03_water_damage.json
│   │       │   │       │   │   │       ├── claim_04_neighbor_injury.json
│   │       │   │       │   │   │       ├── claim_05_auto_collision.json
│   │       │   │       │   │   │       ├── claim_06_low_confidence_escalation.json
│   │       │   │       │   │   │       ├── claim_07_tree_falls_on_car.json
│   │       │   │       │   │   │       └── claim_08_minor_porch_damage.json
│   │       │   │       │   │   ├── tests/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── fakes.py
│   │       │   │       │   │   │   ├── test_antipatterns.py
│   │       │   │       │   │   │   ├── test_fixtures.py
│   │       │   │       │   │   │   ├── test_loop.py
│   │       │   │       │   │   │   └── test_tools.py
│   │       │   │       │   │   └── pyproject.toml
│   │       │   │       │   ├── 01-Agentic_loop.tart.gz
│   │       │   │       │   └── README.md
│   │       │   │       ├── 02-tools-and-audit/
│   │       │   │       │   ├── solution/
│   │       │   │       │   │   ├── claims_intake/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── __main__.py
│   │       │   │       │   │   │   ├── budget.py
│   │       │   │       │   │   │   ├── client.py
│   │       │   │       │   │   │   ├── loop.py
│   │       │   │       │   │   │   ├── pricing.py
│   │       │   │       │   │   │   ├── run.py
│   │       │   │       │   │   │   ├── session.py
│   │       │   │       │   │   │   ├── system_prompt.py
│   │       │   │       │   │   │   ├── tools.py
│   │       │   │       │   │   │   └── tracer.py
│   │       │   │       │   │   ├── fixtures/
│   │       │   │       │   │   │   └── claims/
│   │       │   │       │   │   │       ├── claim_01_kitchen_fire.json
│   │       │   │       │   │   │       ├── claim_02_stolen_bike.json
│   │       │   │       │   │   │       ├── claim_03_water_damage.json
│   │       │   │       │   │   │       ├── claim_04_neighbor_injury.json
│   │       │   │       │   │   │       ├── claim_05_auto_collision.json
│   │       │   │       │   │   │       ├── claim_06_low_confidence_escalation.json
│   │       │   │       │   │   │       ├── claim_07_tree_falls_on_car.json
│   │       │   │       │   │   │       └── claim_08_minor_porch_damage.json
│   │       │   │       │   │   ├── tests/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── fakes.py
│   │       │   │       │   │   │   ├── test_antipatterns.py
│   │       │   │       │   │   │   ├── test_fixtures.py
│   │       │   │       │   │   │   ├── test_loop.py
│   │       │   │       │   │   │   └── test_tools.py
│   │       │   │       │   │   └── pyproject.toml
│   │       │   │       │   ├── starter/
│   │       │   │       │   │   ├── claims_intake/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── __main__.py
│   │       │   │       │   │   │   ├── budget.py
│   │       │   │       │   │   │   ├── client.py
│   │       │   │       │   │   │   ├── loop.py
│   │       │   │       │   │   │   ├── pricing.py
│   │       │   │       │   │   │   ├── run.py
│   │       │   │       │   │   │   ├── session.py
│   │       │   │       │   │   │   ├── system_prompt.py
│   │       │   │       │   │   │   ├── tools.py
│   │       │   │       │   │   │   └── tracer.py
│   │       │   │       │   │   ├── fixtures/
│   │       │   │       │   │   │   └── claims/
│   │       │   │       │   │   │       ├── claim_01_kitchen_fire.json
│   │       │   │       │   │   │       ├── claim_02_stolen_bike.json
│   │       │   │       │   │   │       ├── claim_03_water_damage.json
│   │       │   │       │   │   │       ├── claim_04_neighbor_injury.json
│   │       │   │       │   │   │       ├── claim_05_auto_collision.json
│   │       │   │       │   │   │       ├── claim_06_low_confidence_escalation.json
│   │       │   │       │   │   │       ├── claim_07_tree_falls_on_car.json
│   │       │   │       │   │   │       └── claim_08_minor_porch_damage.json
│   │       │   │       │   │   ├── tests/
│   │       │   │       │   │   │   ├── __init__.py
│   │       │   │       │   │   │   ├── fakes.py
│   │       │   │       │   │   │   ├── test_antipatterns.py
│   │       │   │       │   │   │   ├── test_fixtures.py
│   │       │   │       │   │   │   ├── test_loop.py
│   │       │   │       │   │   │   └── test_tools.py
│   │       │   │       │   │   └── pyproject.toml
│   │       │   │       │   ├── 02-tools-and-audit.tar.gz
│   │       │   │       │   └── README.md
│   │       │   │       └── 03-dynamic-decomposition/
│   │       │   │           ├── solution/
│   │       │   │           │   ├── claims_intake/
│   │       │   │           │   │   ├── __init__.py
│   │       │   │           │   │   ├── __main__.py
│   │       │   │           │   │   ├── budget.py
│   │       │   │           │   │   ├── client.py
│   │       │   │           │   │   ├── loop.py
│   │       │   │           │   │   ├── pricing.py
│   │       │   │           │   │   ├── run.py
│   │       │   │           │   │   ├── session.py
│   │       │   │           │   │   ├── system_prompt.py
│   │       │   │           │   │   ├── tools.py
│   │       │   │           │   │   └── tracer.py
│   │       │   │           │   ├── claims_intake.egg-info/
│   │       │   │           │   │   ├── dependency_links.txt
│   │       │   │           │   │   ├── PKG-INFO
│   │       │   │           │   │   ├── requires.txt
│   │       │   │           │   │   ├── SOURCES.txt
│   │       │   │           │   │   └── top_level.txt
│   │       │   │           │   ├── fixtures/
│   │       │   │           │   │   └── claims/
│   │       │   │           │   │       ├── claim_01_kitchen_fire.json
│   │       │   │           │   │       ├── claim_02_stolen_bike.json
│   │       │   │           │   │       ├── claim_03_water_damage.json
│   │       │   │           │   │       ├── claim_04_neighbor_injury.json
│   │       │   │           │   │       ├── claim_05_auto_collision.json
│   │       │   │           │   │       ├── claim_06_low_confidence_escalation.json
│   │       │   │           │   │       ├── claim_07_tree_falls_on_car.json
│   │       │   │           │   │       └── claim_08_minor_porch_damage.json
│   │       │   │           │   ├── tests/
│   │       │   │           │   │   ├── __init__.py
│   │       │   │           │   │   ├── fakes.py
│   │       │   │           │   │   ├── test_antipatterns.py
│   │       │   │           │   │   ├── test_fixtures.py
│   │       │   │           │   │   ├── test_loop.py
│   │       │   │           │   │   ├── test_run_backstop.py
│   │       │   │           │   │   └── test_tools.py
│   │       │   │           │   └── pyproject.toml
│   │       │   │           ├── starter/
│   │       │   │           │   ├── claims_intake/
│   │       │   │           │   │   ├── __init__.py
│   │       │   │           │   │   ├── __main__.py
│   │       │   │           │   │   ├── budget.py
│   │       │   │           │   │   ├── client.py
│   │       │   │           │   │   ├── loop.py
│   │       │   │           │   │   ├── pricing.py
│   │       │   │           │   │   ├── run.py
│   │       │   │           │   │   ├── session.py
│   │       │   │           │   │   ├── system_prompt.py
│   │       │   │           │   │   ├── tools.py
│   │       │   │           │   │   └── tracer.py
│   │       │   │           │   ├── fixtures/
│   │       │   │           │   │   └── claims/
│   │       │   │           │   │       ├── claim_01_kitchen_fire.json
│   │       │   │           │   │       ├── claim_02_stolen_bike.json
│   │       │   │           │   │       ├── claim_03_water_damage.json
│   │       │   │           │   │       ├── claim_04_neighbor_injury.json
│   │       │   │           │   │       ├── claim_05_auto_collision.json
│   │       │   │           │   │       ├── claim_06_low_confidence_escalation.json
│   │       │   │           │   │       ├── claim_07_tree_falls_on_car.json
│   │       │   │           │   │       └── claim_08_minor_porch_damage.json
│   │       │   │           │   ├── tests/
│   │       │   │           │   │   ├── __init__.py
│   │       │   │           │   │   ├── fakes.py
│   │       │   │           │   │   ├── test_antipatterns.py
│   │       │   │           │   │   ├── test_fixtures.py
│   │       │   │           │   │   ├── test_loop.py
│   │       │   │           │   │   ├── test_run_backstop.py
│   │       │   │           │   │   └── test_tools.py
│   │       │   │           │   └── pyproject.toml
│   │       │   │           ├── 03-dynamic-decomposition.tar.gz
│   │       │   │           └── README.md
│   │       │   ├── Build a Multi-Shift Quality Monitoring System with Claude Orchestration/
│   │       │   │   ├── 01-tiered-state/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   │   ├── recorded_responses/
│   │       │   │   │   │   │   │   └── shift_C_2026-04-30.json
│   │       │   │   │   │   │   └── defects.json
│   │       │   │   │   │   ├── shift_monitor/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── cold.py
│   │       │   │   │   │   │   ├── state.py
│   │       │   │   │   │   │   └── warm.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   └── test_us01_tiered_state.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   └── starter/
│   │       │   │   │       ├── fixtures/
│   │       │   │   │       │   ├── recorded_responses/
│   │       │   │   │       │   │   └── shift_C_2026-04-30.json
│   │       │   │   │       │   └── defects.json
│   │       │   │   │       ├── shift_monitor/
│   │       │   │   │       │   ├── __init__.py
│   │       │   │   │       │   ├── cold.py
│   │       │   │   │       │   ├── state.py
│   │       │   │   │       │   └── warm.py
│   │       │   │   │       ├── tests/
│   │       │   │   │       │   ├── __init__.py
│   │       │   │   │       │   ├── conftest.py
│   │       │   │   │       │   └── test_us01_tiered_state.py
│   │       │   │   │       ├── pyproject.toml
│   │       │   │   │       └── README.md
│   │       │   │   ├── 02-invocation-pipeline/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   │   ├── recorded_responses/
│   │       │   │   │   │   │   │   └── shift_C_2026-04-30.json
│   │       │   │   │   │   │   └── defects.json
│   │       │   │   │   │   ├── shift_monitor/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── cold.py
│   │       │   │   │   │   │   ├── invocation.py
│   │       │   │   │   │   │   ├── pipeline.py
│   │       │   │   │   │   │   ├── scratchpad.py
│   │       │   │   │   │   │   ├── state.py
│   │       │   │   │   │   │   └── warm.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_tiered_state.py
│   │       │   │   │   │   │   └── test_us02_invocation_pipeline.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   └── starter/
│   │       │   │   │       ├── fixtures/
│   │       │   │   │       │   ├── recorded_responses/
│   │       │   │   │       │   │   └── shift_C_2026-04-30.json
│   │       │   │   │       │   └── defects.json
│   │       │   │   │       ├── shift_monitor/
│   │       │   │   │       │   ├── __init__.py
│   │       │   │   │       │   ├── __main__.py
│   │       │   │   │       │   ├── client.py
│   │       │   │   │       │   ├── cold.py
│   │       │   │   │       │   ├── invocation.py
│   │       │   │   │       │   ├── pipeline.py
│   │       │   │   │       │   ├── scratchpad.py
│   │       │   │   │       │   ├── state.py
│   │       │   │   │       │   └── warm.py
│   │       │   │   │       ├── tests/
│   │       │   │   │       │   ├── __init__.py
│   │       │   │   │       │   ├── conftest.py
│   │       │   │   │       │   ├── test_us01_tiered_state.py
│   │       │   │   │       │   └── test_us02_invocation_pipeline.py
│   │       │   │   │       ├── pyproject.toml
│   │       │   │   │       └── README.md
│   │       │   │   ├── 03-crash-recovery/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   │   ├── recorded_responses/
│   │       │   │   │   │   │   │   └── shift_C_2026-04-30.json
│   │       │   │   │   │   │   └── defects.json
│   │       │   │   │   │   ├── shift_monitor/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── cold.py
│   │       │   │   │   │   │   ├── invocation.py
│   │       │   │   │   │   │   ├── manifest.py
│   │       │   │   │   │   │   ├── pipeline.py
│   │       │   │   │   │   │   ├── recovery.py
│   │       │   │   │   │   │   ├── scratchpad.py
│   │       │   │   │   │   │   ├── state.py
│   │       │   │   │   │   │   └── warm.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_tiered_state.py
│   │       │   │   │   │   │   ├── test_us02_invocation_pipeline.py
│   │       │   │   │   │   │   └── test_us03_crash_recovery.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   └── starter/
│   │       │   │   │       ├── fixtures/
│   │       │   │   │       │   ├── recorded_responses/
│   │       │   │   │       │   │   └── shift_C_2026-04-30.json
│   │       │   │   │       │   └── defects.json
│   │       │   │   │       ├── shift_monitor/
│   │       │   │   │       │   ├── __init__.py
│   │       │   │   │       │   ├── __main__.py
│   │       │   │   │       │   ├── client.py
│   │       │   │   │       │   ├── cold.py
│   │       │   │   │       │   ├── invocation.py
│   │       │   │   │       │   ├── manifest.py
│   │       │   │   │       │   ├── pipeline.py
│   │       │   │   │       │   ├── recovery.py
│   │       │   │   │       │   ├── scratchpad.py
│   │       │   │   │       │   ├── state.py
│   │       │   │   │       │   └── warm.py
│   │       │   │   │       ├── tests/
│   │       │   │   │       │   ├── __init__.py
│   │       │   │   │       │   ├── conftest.py
│   │       │   │   │       │   ├── test_us01_tiered_state.py
│   │       │   │   │       │   ├── test_us02_invocation_pipeline.py
│   │       │   │   │       │   └── test_us03_crash_recovery.py
│   │       │   │   │       ├── pyproject.toml
│   │       │   │   │       └── README.md
│   │       │   │   └── 04-fork-scratchpad/
│   │       │   │       ├── solution/
│   │       │   │       │   ├── fixtures/
│   │       │   │       │   │   ├── recorded_responses/
│   │       │   │       │   │   │   └── shift_C_2026-04-30.json
│   │       │   │       │   │   └── defects.json
│   │       │   │       │   ├── shift_monitor/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── __main__.py
│   │       │   │       │   │   ├── client.py
│   │       │   │       │   │   ├── cold.py
│   │       │   │       │   │   ├── fork.py
│   │       │   │       │   │   ├── invocation.py
│   │       │   │       │   │   ├── manifest.py
│   │       │   │       │   │   ├── pipeline.py
│   │       │   │       │   │   ├── recovery.py
│   │       │   │       │   │   ├── scratchpad.py
│   │       │   │       │   │   ├── state.py
│   │       │   │       │   │   └── warm.py
│   │       │   │       │   ├── shift_monitor.egg-info/
│   │       │   │       │   │   ├── dependency_links.txt
│   │       │   │       │   │   ├── entry_points.txt
│   │       │   │       │   │   ├── PKG-INFO
│   │       │   │       │   │   ├── requires.txt
│   │       │   │       │   │   ├── SOURCES.txt
│   │       │   │       │   │   └── top_level.txt
│   │       │   │       │   ├── tests/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── conftest.py
│   │       │   │       │   │   ├── test_us01_tiered_state.py
│   │       │   │       │   │   ├── test_us02_invocation_pipeline.py
│   │       │   │       │   │   ├── test_us03_crash_recovery.py
│   │       │   │       │   │   └── test_us04_fork_scratchpad.py
│   │       │   │       │   ├── pyproject.toml
│   │       │   │       │   └── README.md
│   │       │   │       └── starter/
│   │       │   │           ├── fixtures/
│   │       │   │           │   ├── recorded_responses/
│   │       │   │           │   │   └── shift_C_2026-04-30.json
│   │       │   │           │   └── defects.json
│   │       │   │           ├── shift_monitor/
│   │       │   │           │   ├── __init__.py
│   │       │   │           │   ├── __main__.py
│   │       │   │           │   ├── client.py
│   │       │   │           │   ├── cold.py
│   │       │   │           │   ├── fork.py
│   │       │   │           │   ├── invocation.py
│   │       │   │           │   ├── manifest.py
│   │       │   │           │   ├── pipeline.py
│   │       │   │           │   ├── recovery.py
│   │       │   │           │   ├── scratchpad.py
│   │       │   │           │   ├── state.py
│   │       │   │           │   └── warm.py
│   │       │   │           ├── tests/
│   │       │   │           │   ├── __init__.py
│   │       │   │           │   ├── conftest.py
│   │       │   │           │   ├── test_us01_tiered_state.py
│   │       │   │           │   ├── test_us02_invocation_pipeline.py
│   │       │   │           │   ├── test_us03_crash_recovery.py
│   │       │   │           │   └── test_us04_fork_scratchpad.py
│   │       │   │           ├── pyproject.toml
│   │       │   │           └── README.md
│   │       │   ├── Configure Claude Code for a Multi-Surface Monorepo Team/
│   │       │   │   ├── 01-compose-modular-claude-code-configuration/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── ecommerce_team_config/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── claude_md.py
│   │       │   │   │   │   │   ├── command.py
│   │       │   │   │   │   │   ├── frontmatter.py
│   │       │   │   │   │   │   ├── imports.py
│   │       │   │   │   │   │   ├── plan_mode_doc.py
│   │       │   │   │   │   │   ├── rules.py
│   │       │   │   │   │   │   ├── skill.py
│   │       │   │   │   │   │   └── tool_allowlist.py
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   ├── src/
│   │       │   │   │   │   │   ├── api/
│   │       │   │   │   │   │   │   ├── _lib/
│   │       │   │   │   │   │   │   │   ├── error.ts
│   │       │   │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   │   ├── _schemas/
│   │       │   │   │   │   │   │   │   ├── billing.ts
│   │       │   │   │   │   │   │   │   └── orders.ts
│   │       │   │   │   │   │   │   ├── billing/
│   │       │   │   │   │   │   │   │   └── issue.ts
│   │       │   │   │   │   │   │   └── orders/
│   │       │   │   │   │   │   │       ├── handler.ts
│   │       │   │   │   │   │   │       └── refund.ts
│   │       │   │   │   │   │   ├── components/
│   │       │   │   │   │   │   │   ├── Cart/
│   │       │   │   │   │   │   │   │   ├── Cart.test.tsx
│   │       │   │   │   │   │   │   │   └── Cart.tsx
│   │       │   │   │   │   │   │   ├── Checkout/
│   │       │   │   │   │   │   │   │   └── Checkout.tsx
│   │       │   │   │   │   │   │   └── MiniCart/
│   │       │   │   │   │   │   │       └── MiniCart.tsx
│   │       │   │   │   │   │   ├── db/
│   │       │   │   │   │   │   │   ├── orders.ts
│   │       │   │   │   │   │   │   ├── pool.ts
│   │       │   │   │   │   │   │   ├── tx.ts
│   │       │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   ├── services/
│   │       │   │   │   │   │   │   └── payment.ts
│   │       │   │   │   │   │   └── types/
│   │       │   │   │   │   │       └── cart.ts
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │   │   │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │   │   │   │   ├── test_us03_review_command.py
│   │       │   │   │   │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │   │   │   │   └── test_us05_plan_mode_doc.py
│   │       │   │   │   │   ├── CLAUDE.md
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── starter/
│   │       │   │   │   │   ├── ecommerce_team_config/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── claude_md.py
│   │       │   │   │   │   │   ├── command.py
│   │       │   │   │   │   │   ├── frontmatter.py
│   │       │   │   │   │   │   ├── imports.py
│   │       │   │   │   │   │   ├── plan_mode_doc.py
│   │       │   │   │   │   │   ├── rules.py
│   │       │   │   │   │   │   ├── skill.py
│   │       │   │   │   │   │   └── tool_allowlist.py
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   ├── src/
│   │       │   │   │   │   │   ├── api/
│   │       │   │   │   │   │   │   ├── _lib/
│   │       │   │   │   │   │   │   │   ├── error.ts
│   │       │   │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   │   ├── _schemas/
│   │       │   │   │   │   │   │   │   ├── billing.ts
│   │       │   │   │   │   │   │   │   └── orders.ts
│   │       │   │   │   │   │   │   ├── billing/
│   │       │   │   │   │   │   │   │   └── issue.ts
│   │       │   │   │   │   │   │   └── orders/
│   │       │   │   │   │   │   │       ├── handler.ts
│   │       │   │   │   │   │   │       └── refund.ts
│   │       │   │   │   │   │   ├── components/
│   │       │   │   │   │   │   │   ├── Cart/
│   │       │   │   │   │   │   │   │   ├── Cart.test.tsx
│   │       │   │   │   │   │   │   │   └── Cart.tsx
│   │       │   │   │   │   │   │   ├── Checkout/
│   │       │   │   │   │   │   │   │   └── Checkout.tsx
│   │       │   │   │   │   │   │   └── MiniCart/
│   │       │   │   │   │   │   │       └── MiniCart.tsx
│   │       │   │   │   │   │   ├── db/
│   │       │   │   │   │   │   │   ├── orders.ts
│   │       │   │   │   │   │   │   ├── pool.ts
│   │       │   │   │   │   │   │   ├── tx.ts
│   │       │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   ├── services/
│   │       │   │   │   │   │   │   └── payment.ts
│   │       │   │   │   │   │   └── types/
│   │       │   │   │   │   │       └── cart.ts
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │   │   │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │   │   │   │   ├── test_us03_review_command.py
│   │       │   │   │   │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │   │   │   │   └── test_us05_plan_mode_doc.py
│   │       │   │   │   │   ├── CLAUDE.md
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   └── README.md
│   │       │   │   ├── 02-author-project-scoped-review-command/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── ecommerce_team_config/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── claude_md.py
│   │       │   │   │   │   │   ├── command.py
│   │       │   │   │   │   │   ├── frontmatter.py
│   │       │   │   │   │   │   ├── imports.py
│   │       │   │   │   │   │   ├── plan_mode_doc.py
│   │       │   │   │   │   │   ├── rules.py
│   │       │   │   │   │   │   ├── skill.py
│   │       │   │   │   │   │   └── tool_allowlist.py
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   ├── src/
│   │       │   │   │   │   │   ├── api/
│   │       │   │   │   │   │   │   ├── _lib/
│   │       │   │   │   │   │   │   │   ├── error.ts
│   │       │   │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   │   ├── _schemas/
│   │       │   │   │   │   │   │   │   ├── billing.ts
│   │       │   │   │   │   │   │   │   └── orders.ts
│   │       │   │   │   │   │   │   ├── billing/
│   │       │   │   │   │   │   │   │   └── issue.ts
│   │       │   │   │   │   │   │   └── orders/
│   │       │   │   │   │   │   │       ├── handler.ts
│   │       │   │   │   │   │   │       └── refund.ts
│   │       │   │   │   │   │   ├── components/
│   │       │   │   │   │   │   │   ├── Cart/
│   │       │   │   │   │   │   │   │   ├── Cart.test.tsx
│   │       │   │   │   │   │   │   │   └── Cart.tsx
│   │       │   │   │   │   │   │   ├── Checkout/
│   │       │   │   │   │   │   │   │   └── Checkout.tsx
│   │       │   │   │   │   │   │   └── MiniCart/
│   │       │   │   │   │   │   │       └── MiniCart.tsx
│   │       │   │   │   │   │   ├── db/
│   │       │   │   │   │   │   │   ├── orders.ts
│   │       │   │   │   │   │   │   ├── pool.ts
│   │       │   │   │   │   │   │   ├── tx.ts
│   │       │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   ├── services/
│   │       │   │   │   │   │   │   └── payment.ts
│   │       │   │   │   │   │   └── types/
│   │       │   │   │   │   │       └── cart.ts
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │   │   │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │   │   │   │   ├── test_us03_review_command.py
│   │       │   │   │   │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │   │   │   │   └── test_us05_plan_mode_doc.py
│   │       │   │   │   │   ├── CLAUDE.md
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── starter/
│   │       │   │   │   │   ├── ecommerce_team_config/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── claude_md.py
│   │       │   │   │   │   │   ├── command.py
│   │       │   │   │   │   │   ├── frontmatter.py
│   │       │   │   │   │   │   ├── imports.py
│   │       │   │   │   │   │   ├── plan_mode_doc.py
│   │       │   │   │   │   │   ├── rules.py
│   │       │   │   │   │   │   ├── skill.py
│   │       │   │   │   │   │   └── tool_allowlist.py
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   ├── src/
│   │       │   │   │   │   │   ├── api/
│   │       │   │   │   │   │   │   ├── _lib/
│   │       │   │   │   │   │   │   │   ├── error.ts
│   │       │   │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   │   ├── _schemas/
│   │       │   │   │   │   │   │   │   ├── billing.ts
│   │       │   │   │   │   │   │   │   └── orders.ts
│   │       │   │   │   │   │   │   ├── billing/
│   │       │   │   │   │   │   │   │   └── issue.ts
│   │       │   │   │   │   │   │   └── orders/
│   │       │   │   │   │   │   │       ├── handler.ts
│   │       │   │   │   │   │   │       └── refund.ts
│   │       │   │   │   │   │   ├── components/
│   │       │   │   │   │   │   │   ├── Cart/
│   │       │   │   │   │   │   │   │   ├── Cart.test.tsx
│   │       │   │   │   │   │   │   │   └── Cart.tsx
│   │       │   │   │   │   │   │   ├── Checkout/
│   │       │   │   │   │   │   │   │   └── Checkout.tsx
│   │       │   │   │   │   │   │   └── MiniCart/
│   │       │   │   │   │   │   │       └── MiniCart.tsx
│   │       │   │   │   │   │   ├── db/
│   │       │   │   │   │   │   │   ├── orders.ts
│   │       │   │   │   │   │   │   ├── pool.ts
│   │       │   │   │   │   │   │   ├── tx.ts
│   │       │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   ├── services/
│   │       │   │   │   │   │   │   └── payment.ts
│   │       │   │   │   │   │   └── types/
│   │       │   │   │   │   │       └── cart.ts
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │   │   │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │   │   │   │   ├── test_us03_review_command.py
│   │       │   │   │   │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │   │   │   │   └── test_us05_plan_mode_doc.py
│   │       │   │   │   │   ├── CLAUDE.md
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   └── README.md
│   │       │   │   ├── 03-author-forked-deploy-check-skill/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── ecommerce_team_config/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── claude_md.py
│   │       │   │   │   │   │   ├── command.py
│   │       │   │   │   │   │   ├── frontmatter.py
│   │       │   │   │   │   │   ├── imports.py
│   │       │   │   │   │   │   ├── plan_mode_doc.py
│   │       │   │   │   │   │   ├── rules.py
│   │       │   │   │   │   │   ├── skill.py
│   │       │   │   │   │   │   └── tool_allowlist.py
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   ├── src/
│   │       │   │   │   │   │   ├── api/
│   │       │   │   │   │   │   │   ├── _lib/
│   │       │   │   │   │   │   │   │   ├── error.ts
│   │       │   │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   │   ├── _schemas/
│   │       │   │   │   │   │   │   │   ├── billing.ts
│   │       │   │   │   │   │   │   │   └── orders.ts
│   │       │   │   │   │   │   │   ├── billing/
│   │       │   │   │   │   │   │   │   └── issue.ts
│   │       │   │   │   │   │   │   └── orders/
│   │       │   │   │   │   │   │       ├── handler.ts
│   │       │   │   │   │   │   │       └── refund.ts
│   │       │   │   │   │   │   ├── components/
│   │       │   │   │   │   │   │   ├── Cart/
│   │       │   │   │   │   │   │   │   ├── Cart.test.tsx
│   │       │   │   │   │   │   │   │   └── Cart.tsx
│   │       │   │   │   │   │   │   ├── Checkout/
│   │       │   │   │   │   │   │   │   └── Checkout.tsx
│   │       │   │   │   │   │   │   └── MiniCart/
│   │       │   │   │   │   │   │       └── MiniCart.tsx
│   │       │   │   │   │   │   ├── db/
│   │       │   │   │   │   │   │   ├── orders.ts
│   │       │   │   │   │   │   │   ├── pool.ts
│   │       │   │   │   │   │   │   ├── tx.ts
│   │       │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   ├── services/
│   │       │   │   │   │   │   │   └── payment.ts
│   │       │   │   │   │   │   └── types/
│   │       │   │   │   │   │       └── cart.ts
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │   │   │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │   │   │   │   ├── test_us03_review_command.py
│   │       │   │   │   │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │   │   │   │   └── test_us05_plan_mode_doc.py
│   │       │   │   │   │   ├── CLAUDE.md
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── starter/
│   │       │   │   │   │   ├── ecommerce_team_config/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── claude_md.py
│   │       │   │   │   │   │   ├── command.py
│   │       │   │   │   │   │   ├── frontmatter.py
│   │       │   │   │   │   │   ├── imports.py
│   │       │   │   │   │   │   ├── plan_mode_doc.py
│   │       │   │   │   │   │   ├── rules.py
│   │       │   │   │   │   │   ├── skill.py
│   │       │   │   │   │   │   └── tool_allowlist.py
│   │       │   │   │   │   ├── fixtures/
│   │       │   │   │   │   ├── src/
│   │       │   │   │   │   │   ├── api/
│   │       │   │   │   │   │   │   ├── _lib/
│   │       │   │   │   │   │   │   │   ├── error.ts
│   │       │   │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   │   ├── _schemas/
│   │       │   │   │   │   │   │   │   ├── billing.ts
│   │       │   │   │   │   │   │   │   └── orders.ts
│   │       │   │   │   │   │   │   ├── billing/
│   │       │   │   │   │   │   │   │   └── issue.ts
│   │       │   │   │   │   │   │   └── orders/
│   │       │   │   │   │   │   │       ├── handler.ts
│   │       │   │   │   │   │   │       └── refund.ts
│   │       │   │   │   │   │   ├── components/
│   │       │   │   │   │   │   │   ├── Cart/
│   │       │   │   │   │   │   │   │   ├── Cart.test.tsx
│   │       │   │   │   │   │   │   │   └── Cart.tsx
│   │       │   │   │   │   │   │   ├── Checkout/
│   │       │   │   │   │   │   │   │   └── Checkout.tsx
│   │       │   │   │   │   │   │   └── MiniCart/
│   │       │   │   │   │   │   │       └── MiniCart.tsx
│   │       │   │   │   │   │   ├── db/
│   │       │   │   │   │   │   │   ├── orders.ts
│   │       │   │   │   │   │   │   ├── pool.ts
│   │       │   │   │   │   │   │   ├── tx.ts
│   │       │   │   │   │   │   │   └── types.ts
│   │       │   │   │   │   │   ├── services/
│   │       │   │   │   │   │   │   └── payment.ts
│   │       │   │   │   │   │   └── types/
│   │       │   │   │   │   │       └── cart.ts
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── conftest.py
│   │       │   │   │   │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │   │   │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │   │   │   │   ├── test_us03_review_command.py
│   │       │   │   │   │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │   │   │   │   └── test_us05_plan_mode_doc.py
│   │       │   │   │   │   ├── CLAUDE.md
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   └── README.md
│   │       │   │   └── 04-plan-mode-and-explore-decision-doc/
│   │       │   │       ├── solution/
│   │       │   │       │   ├── docs/
│   │       │   │       │   │   └── plan-mode-vs-direct-execution.md
│   │       │   │       │   ├── ecommerce_team_config/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── __main__.py
│   │       │   │       │   │   ├── claude_md.py
│   │       │   │       │   │   ├── command.py
│   │       │   │       │   │   ├── frontmatter.py
│   │       │   │       │   │   ├── imports.py
│   │       │   │       │   │   ├── plan_mode_doc.py
│   │       │   │       │   │   ├── rules.py
│   │       │   │       │   │   ├── skill.py
│   │       │   │       │   │   └── tool_allowlist.py
│   │       │   │       │   ├── ecommerce_team_config.egg-info/
│   │       │   │       │   │   ├── dependency_links.txt
│   │       │   │       │   │   ├── entry_points.txt
│   │       │   │       │   │   ├── PKG-INFO
│   │       │   │       │   │   ├── requires.txt
│   │       │   │       │   │   ├── SOURCES.txt
│   │       │   │       │   │   └── top_level.txt
│   │       │   │       │   ├── fixtures/
│   │       │   │       │   ├── src/
│   │       │   │       │   │   ├── api/
│   │       │   │       │   │   │   ├── _lib/
│   │       │   │       │   │   │   │   ├── error.ts
│   │       │   │       │   │   │   │   └── types.ts
│   │       │   │       │   │   │   ├── _schemas/
│   │       │   │       │   │   │   │   ├── billing.ts
│   │       │   │       │   │   │   │   └── orders.ts
│   │       │   │       │   │   │   ├── billing/
│   │       │   │       │   │   │   │   └── issue.ts
│   │       │   │       │   │   │   └── orders/
│   │       │   │       │   │   │       ├── handler.ts
│   │       │   │       │   │   │       └── refund.ts
│   │       │   │       │   │   ├── components/
│   │       │   │       │   │   │   ├── Cart/
│   │       │   │       │   │   │   │   ├── Cart.test.tsx
│   │       │   │       │   │   │   │   └── Cart.tsx
│   │       │   │       │   │   │   ├── Checkout/
│   │       │   │       │   │   │   │   └── Checkout.tsx
│   │       │   │       │   │   │   └── MiniCart/
│   │       │   │       │   │   │       └── MiniCart.tsx
│   │       │   │       │   │   ├── db/
│   │       │   │       │   │   │   ├── orders.ts
│   │       │   │       │   │   │   ├── pool.ts
│   │       │   │       │   │   │   ├── tx.ts
│   │       │   │       │   │   │   └── types.ts
│   │       │   │       │   │   ├── services/
│   │       │   │       │   │   │   └── payment.ts
│   │       │   │       │   │   └── types/
│   │       │   │       │   │       └── cart.ts
│   │       │   │       │   ├── tests/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── conftest.py
│   │       │   │       │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │       │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │       │   │   ├── test_us03_review_command.py
│   │       │   │       │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │       │   │   └── test_us05_plan_mode_doc.py
│   │       │   │       │   ├── CLAUDE.md
│   │       │   │       │   ├── pyproject.toml
│   │       │   │       │   └── README.md
│   │       │   │       ├── starter/
│   │       │   │       │   ├── docs/
│   │       │   │       │   │   └── plan-mode-vs-direct-execution.md
│   │       │   │       │   ├── ecommerce_team_config/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── __main__.py
│   │       │   │       │   │   ├── claude_md.py
│   │       │   │       │   │   ├── command.py
│   │       │   │       │   │   ├── frontmatter.py
│   │       │   │       │   │   ├── imports.py
│   │       │   │       │   │   ├── plan_mode_doc.py
│   │       │   │       │   │   ├── rules.py
│   │       │   │       │   │   ├── skill.py
│   │       │   │       │   │   └── tool_allowlist.py
│   │       │   │       │   ├── fixtures/
│   │       │   │       │   ├── src/
│   │       │   │       │   │   ├── api/
│   │       │   │       │   │   │   ├── _lib/
│   │       │   │       │   │   │   │   ├── error.ts
│   │       │   │       │   │   │   │   └── types.ts
│   │       │   │       │   │   │   ├── _schemas/
│   │       │   │       │   │   │   │   ├── billing.ts
│   │       │   │       │   │   │   │   └── orders.ts
│   │       │   │       │   │   │   ├── billing/
│   │       │   │       │   │   │   │   └── issue.ts
│   │       │   │       │   │   │   └── orders/
│   │       │   │       │   │   │       ├── handler.ts
│   │       │   │       │   │   │       └── refund.ts
│   │       │   │       │   │   ├── components/
│   │       │   │       │   │   │   ├── Cart/
│   │       │   │       │   │   │   │   ├── Cart.test.tsx
│   │       │   │       │   │   │   │   └── Cart.tsx
│   │       │   │       │   │   │   ├── Checkout/
│   │       │   │       │   │   │   │   └── Checkout.tsx
│   │       │   │       │   │   │   └── MiniCart/
│   │       │   │       │   │   │       └── MiniCart.tsx
│   │       │   │       │   │   ├── db/
│   │       │   │       │   │   │   ├── orders.ts
│   │       │   │       │   │   │   ├── pool.ts
│   │       │   │       │   │   │   ├── tx.ts
│   │       │   │       │   │   │   └── types.ts
│   │       │   │       │   │   ├── services/
│   │       │   │       │   │   │   └── payment.ts
│   │       │   │       │   │   └── types/
│   │       │   │       │   │       └── cart.ts
│   │       │   │       │   ├── tests/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── conftest.py
│   │       │   │       │   │   ├── test_us01_claude_md_hierarchy.py
│   │       │   │       │   │   ├── test_us02_path_scoped_rules.py
│   │       │   │       │   │   ├── test_us03_review_command.py
│   │       │   │       │   │   ├── test_us04_deploy_check_skill.py
│   │       │   │       │   │   └── test_us05_plan_mode_doc.py
│   │       │   │       │   ├── CLAUDE.md
│   │       │   │       │   ├── pyproject.toml
│   │       │   │       │   └── README.md
│   │       │   │       └── README.md
│   │       │   ├── Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/
│   │       │   │   ├── 01-prune-tool-output/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── retail_context/
│   │       │   │   │   │   │   ├── prompts/
│   │       │   │   │   │   │   │   └── compression_prompt.md
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── assemble.py
│   │       │   │   │   │   │   ├── case_facts.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── compressor.py
│   │       │   │   │   │   │   ├── evaluate.py
│   │       │   │   │   │   │   ├── pruner.py
│   │       │   │   │   │   │   ├── run.py
│   │       │   │   │   │   │   ├── tokens.py
│   │       │   │   │   │   │   └── transcript.py
│   │       │   │   │   │   ├── scripts/
│   │       │   │   │   │   │   └── generate_transcript.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── test_antipatterns.py
│   │       │   │   │   │   │   ├── test_assemble.py
│   │       │   │   │   │   │   ├── test_case_facts.py
│   │       │   │   │   │   │   ├── test_compressor.py
│   │       │   │   │   │   │   ├── test_pruner.py
│   │       │   │   │   │   │   ├── test_tokens.py
│   │       │   │   │   │   │   └── test_transcript.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── starter/
│   │       │   │   │   │   ├── retail_context/
│   │       │   │   │   │   │   ├── prompts/
│   │       │   │   │   │   │   │   └── compression_prompt.md
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── assemble.py
│   │       │   │   │   │   │   ├── case_facts.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── compressor.py
│   │       │   │   │   │   │   ├── evaluate.py
│   │       │   │   │   │   │   ├── pruner.py
│   │       │   │   │   │   │   ├── run.py
│   │       │   │   │   │   │   ├── tokens.py
│   │       │   │   │   │   │   └── transcript.py
│   │       │   │   │   │   ├── scripts/
│   │       │   │   │   │   │   └── generate_transcript.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── test_antipatterns.py
│   │       │   │   │   │   │   ├── test_assemble.py
│   │       │   │   │   │   │   ├── test_case_facts.py
│   │       │   │   │   │   │   ├── test_compressor.py
│   │       │   │   │   │   │   ├── test_pruner.py
│   │       │   │   │   │   │   ├── test_tokens.py
│   │       │   │   │   │   │   └── test_transcript.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── 01-prune-tool-output.tar.gz
│   │       │   │   │   └── README.md
│   │       │   │   ├── 02-case-facts-block/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── retail_context/
│   │       │   │   │   │   │   ├── prompts/
│   │       │   │   │   │   │   │   └── compression_prompt.md
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── assemble.py
│   │       │   │   │   │   │   ├── case_facts.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── compressor.py
│   │       │   │   │   │   │   ├── evaluate.py
│   │       │   │   │   │   │   ├── pruner.py
│   │       │   │   │   │   │   ├── run.py
│   │       │   │   │   │   │   ├── tokens.py
│   │       │   │   │   │   │   └── transcript.py
│   │       │   │   │   │   ├── scripts/
│   │       │   │   │   │   │   └── generate_transcript.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── test_antipatterns.py
│   │       │   │   │   │   │   ├── test_assemble.py
│   │       │   │   │   │   │   ├── test_case_facts.py
│   │       │   │   │   │   │   ├── test_compressor.py
│   │       │   │   │   │   │   ├── test_pruner.py
│   │       │   │   │   │   │   ├── test_tokens.py
│   │       │   │   │   │   │   └── test_transcript.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── starter/
│   │       │   │   │   │   ├── retail_context/
│   │       │   │   │   │   │   ├── prompts/
│   │       │   │   │   │   │   │   └── compression_prompt.md
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── assemble.py
│   │       │   │   │   │   │   ├── case_facts.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── compressor.py
│   │       │   │   │   │   │   ├── evaluate.py
│   │       │   │   │   │   │   ├── pruner.py
│   │       │   │   │   │   │   ├── run.py
│   │       │   │   │   │   │   ├── tokens.py
│   │       │   │   │   │   │   └── transcript.py
│   │       │   │   │   │   ├── scripts/
│   │       │   │   │   │   │   └── generate_transcript.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── test_antipatterns.py
│   │       │   │   │   │   │   ├── test_assemble.py
│   │       │   │   │   │   │   ├── test_case_facts.py
│   │       │   │   │   │   │   ├── test_compressor.py
│   │       │   │   │   │   │   ├── test_pruner.py
│   │       │   │   │   │   │   ├── test_tokens.py
│   │       │   │   │   │   │   └── test_transcript.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── 02-case-facts-block.tar.gz
│   │       │   │   │   └── README.md
│   │       │   │   ├── 03-compress-with-budget/
│   │       │   │   │   ├── solution/
│   │       │   │   │   │   ├── retail_context/
│   │       │   │   │   │   │   ├── prompts/
│   │       │   │   │   │   │   │   └── compression_prompt.md
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── assemble.py
│   │       │   │   │   │   │   ├── case_facts.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── compressor.py
│   │       │   │   │   │   │   ├── evaluate.py
│   │       │   │   │   │   │   ├── pruner.py
│   │       │   │   │   │   │   ├── run.py
│   │       │   │   │   │   │   ├── tokens.py
│   │       │   │   │   │   │   └── transcript.py
│   │       │   │   │   │   ├── scripts/
│   │       │   │   │   │   │   └── generate_transcript.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── test_antipatterns.py
│   │       │   │   │   │   │   ├── test_assemble.py
│   │       │   │   │   │   │   ├── test_case_facts.py
│   │       │   │   │   │   │   ├── test_compressor.py
│   │       │   │   │   │   │   ├── test_pruner.py
│   │       │   │   │   │   │   ├── test_tokens.py
│   │       │   │   │   │   │   └── test_transcript.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── starter/
│   │       │   │   │   │   ├── retail_context/
│   │       │   │   │   │   │   ├── prompts/
│   │       │   │   │   │   │   │   └── compression_prompt.md
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── __main__.py
│   │       │   │   │   │   │   ├── assemble.py
│   │       │   │   │   │   │   ├── case_facts.py
│   │       │   │   │   │   │   ├── client.py
│   │       │   │   │   │   │   ├── compressor.py
│   │       │   │   │   │   │   ├── evaluate.py
│   │       │   │   │   │   │   ├── pruner.py
│   │       │   │   │   │   │   ├── run.py
│   │       │   │   │   │   │   ├── tokens.py
│   │       │   │   │   │   │   └── transcript.py
│   │       │   │   │   │   ├── scripts/
│   │       │   │   │   │   │   └── generate_transcript.py
│   │       │   │   │   │   ├── tests/
│   │       │   │   │   │   │   ├── __init__.py
│   │       │   │   │   │   │   ├── test_antipatterns.py
│   │       │   │   │   │   │   ├── test_assemble.py
│   │       │   │   │   │   │   ├── test_case_facts.py
│   │       │   │   │   │   │   ├── test_compressor.py
│   │       │   │   │   │   │   ├── test_pruner.py
│   │       │   │   │   │   │   ├── test_tokens.py
│   │       │   │   │   │   │   └── test_transcript.py
│   │       │   │   │   │   ├── pyproject.toml
│   │       │   │   │   │   └── README.md
│   │       │   │   │   ├── 03-compress-with-budget
│   │       │   │   │   └── README.md
│   │       │   │   └── 04-assemble-and-locate/
│   │       │   │       ├── solution/
│   │       │   │       │   ├── retail_context/
│   │       │   │       │   │   ├── prompts/
│   │       │   │       │   │   │   └── compression_prompt.md
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── __main__.py
│   │       │   │       │   │   ├── assemble.py
│   │       │   │       │   │   ├── case_facts.py
│   │       │   │       │   │   ├── client.py
│   │       │   │       │   │   ├── compressor.py
│   │       │   │       │   │   ├── evaluate.py
│   │       │   │       │   │   ├── pruner.py
│   │       │   │       │   │   ├── run.py
│   │       │   │       │   │   ├── tokens.py
│   │       │   │       │   │   └── transcript.py
│   │       │   │       │   ├── retail_context.egg-info/
│   │       │   │       │   │   ├── dependency_links.txt
│   │       │   │       │   │   ├── PKG-INFO
│   │       │   │       │   │   ├── requires.txt
│   │       │   │       │   │   ├── SOURCES.txt
│   │       │   │       │   │   └── top_level.txt
│   │       │   │       │   ├── scripts/
│   │       │   │       │   │   └── generate_transcript.py
│   │       │   │       │   ├── tests/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── test_antipatterns.py
│   │       │   │       │   │   ├── test_assemble.py
│   │       │   │       │   │   ├── test_case_facts.py
│   │       │   │       │   │   ├── test_compressor.py
│   │       │   │       │   │   ├── test_pruner.py
│   │       │   │       │   │   ├── test_tokens.py
│   │       │   │       │   │   └── test_transcript.py
│   │       │   │       │   ├── pyproject.toml
│   │       │   │       │   └── README.md
│   │       │   │       ├── starter/
│   │       │   │       │   ├── retail_context/
│   │       │   │       │   │   ├── prompts/
│   │       │   │       │   │   │   └── compression_prompt.md
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── __main__.py
│   │       │   │       │   │   ├── assemble.py
│   │       │   │       │   │   ├── case_facts.py
│   │       │   │       │   │   ├── client.py
│   │       │   │       │   │   ├── compressor.py
│   │       │   │       │   │   ├── evaluate.py
│   │       │   │       │   │   ├── pruner.py
│   │       │   │       │   │   ├── run.py
│   │       │   │       │   │   ├── tokens.py
│   │       │   │       │   │   └── transcript.py
│   │       │   │       │   ├── scripts/
│   │       │   │       │   │   └── generate_transcript.py
│   │       │   │       │   ├── tests/
│   │       │   │       │   │   ├── __init__.py
│   │       │   │       │   │   ├── test_antipatterns.py
│   │       │   │       │   │   ├── test_assemble.py
│   │       │   │       │   │   ├── test_case_facts.py
│   │       │   │       │   │   ├── test_compressor.py
│   │       │   │       │   │   ├── test_pruner.py
│   │       │   │       │   │   ├── test_tokens.py
│   │       │   │       │   │   └── test_transcript.py
│   │       │   │       │   ├── pyproject.toml
│   │       │   │       │   └── README.md
│   │       │   │       ├── 04-assemble-and-locate.tar.gz
│   │       │   │       └── README.md
│   │       │   ├── Project-Harness Engineering with Claude and Claude Code/
│   │       │   │   ├── README.md
│   │       │   │   └── reflection-brief-template.md
│   │       │   ├── CODEOWNERS
│   │       │   ├── LICENSE.md
│   │       │   └── README.md
│   │       ├── Harness Engineering with Claude and Claude Code Project.md
│   │       └── Pasted image 20261122114615.png
│   ├── study_files/
│   │   ├── deep-dive-1-claude-models-and-extended-thinking.ipynb
│   │   ├── deep-dive-2-agentic-architecture-and-claude-code-config.ipynb
│   │   ├── deep-dive-3-agent-sdk-and-custom-tools.ipynb
│   │   ├── deep-dive-4-structured-outputs-and-context-engineering.ipynb
│   │   ├── deep-dive-5-claude-skills-and-mcp-integration.ipynb
│   │   ├── deep-dive-6-multi-agent-orchestration-and-tdd-with-ai.ipynb
│   │   └── deep-dive-7-evaluating-agents-and-computer-use.ipynb
│   ├── udacity_files/
│   │   └── cd14715-claude-code-classroom/
│   │       ├── lesson-00-warm-up/
│   │       │   └── exercise/
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   └── hello-agent.ts
│   │       │           ├── package.json
│   │       │           └── README.md
│   │       ├── lesson-01-model-selection/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── helpers.ts
│   │       │   │   │   ├── index.ts
│   │       │   │   │   ├── models.ts
│   │       │   │   │   └── sample-alerts.ts
│   │       │   │   ├── package.json
│   │       │   │   ├── README.md
│   │       │   │   └── tsconfig.json
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── classifier.ts
│   │       │       │   │   ├── helpers.ts
│   │       │       │   │   ├── models.ts
│   │       │       │   │   └── sample-tickets.ts
│   │       │       │   ├── package.json
│   │       │       │   ├── README.md
│   │       │       │   └── tsconfig.json
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── classifier.ts
│   │       │           │   ├── helpers.ts
│   │       │           │   ├── models.ts
│   │       │           │   └── sample-tickets.ts
│   │       │           ├── package.json
│   │       │           ├── README.md
│   │       │           └── tsconfig.json
│   │       ├── lesson-02-extended-thinking/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── incident-analyzer.ts
│   │       │   │   │   ├── index.ts
│   │       │   │   │   └── sample-incidents.ts
│   │       │   │   ├── package.json
│   │       │   │   ├── README.md
│   │       │   │   └── tsconfig.json
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── fraud-analyzer.ts
│   │       │       │   │   ├── index.ts
│   │       │       │   │   └── sample-transactions.ts
│   │       │       │   ├── package.json
│   │       │       │   ├── README.md
│   │       │       │   └── tsconfig.json
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── fraud-analyzer.ts
│   │       │           │   ├── index.ts
│   │       │           │   └── sample-transactions.ts
│   │       │           ├── package.json
│   │       │           ├── README.md
│   │       │           └── tsconfig.json
│   │       ├── lesson-03-agentic-architecture/
│   │       │   ├── demo/
│   │       │   │   ├── diagrams/
│   │       │   │   │   ├── multi-agent.mmd
│   │       │   │   │   ├── multi-agent.svg
│   │       │   │   │   ├── sequence.mmd
│   │       │   │   │   ├── sequence.svg
│   │       │   │   │   ├── single-agent.mmd
│   │       │   │   │   ├── single-agent.svg
│   │       │   │   │   ├── workflow.mmd
│   │       │   │   │   └── workflow.svg
│   │       │   │   ├── ARCHITECTURE.md
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── diagrams/
│   │       │       │   │   ├── multi-agent.mmd
│   │       │       │   │   ├── multi-agent.svg
│   │       │       │   │   ├── sequence.mmd
│   │       │       │   │   ├── sequence.svg
│   │       │       │   │   ├── single-agent.mmd
│   │       │       │   │   ├── single-agent.svg
│   │       │       │   │   ├── sla-monitoring.mmd
│   │       │       │   │   ├── sla-monitoring.svg
│   │       │       │   │   ├── workflow.mmd
│   │       │       │   │   └── workflow.svg
│   │       │       │   ├── ARCHITECTURE.md
│   │       │       │   └── README.md
│   │       │       └── starter/
│   │       │           ├── diagrams/
│   │       │           │   ├── multi-agent.mmd
│   │       │           │   ├── sequence.mmd
│   │       │           │   ├── single-agent.mmd
│   │       │           │   ├── single-agent.svg
│   │       │           │   ├── sla-monitoring.mmd
│   │       │           │   └── workflow.mmd
│   │       │           ├── ARCHITECTURE.md
│   │       │           └── README.md
│   │       ├── lesson-04-claude-code-config/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   └── example.ts
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   └── README.md
│   │       │       ├── starter/
│   │       │       │   ├── sample-tickets/
│   │       │       │   │   ├── billing.txt
│   │       │       │   │   ├── general.txt
│   │       │       │   │   └── technical.txt
│   │       │       │   └── README.md
│   │       │       └── README.md
│   │       ├── lesson-05-agent-sdk/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── document-summarizer.ts
│   │       │   │   │   ├── index.ts
│   │       │   │   │   └── sample-api-guide.md
│   │       │   │   ├── package.json
│   │       │   │   ├── README.md
│   │       │   │   └── tsconfig.json
│   │       │   ├── exercise/
│   │       │   │   ├── solution/
│   │       │   │   │   ├── src/
│   │       │   │   │   │   ├── contracts/
│   │       │   │   │   │   │   ├── consulting.txt
│   │       │   │   │   │   │   ├── email.txt
│   │       │   │   │   │   │   ├── saas.txt
│   │       │   │   │   │   │   └── vendor.txt
│   │       │   │   │   │   ├── standardized/
│   │       │   │   │   │   │   ├── standardized-email.md
│   │       │   │   │   │   │   └── standardized-saas.md
│   │       │   │   │   │   ├── contract-standardizer.ts
│   │       │   │   │   │   ├── index.ts
│   │       │   │   │   │   └── sample-contracts.ts
│   │       │   │   │   ├── package.json
│   │       │   │   │   └── README.md
│   │       │   │   └── starter/
│   │       │   │       ├── src/
│   │       │   │       │   ├── contracts/
│   │       │   │       │   │   ├── consulting.txt
│   │       │   │       │   │   ├── email.txt
│   │       │   │       │   │   ├── saas.txt
│   │       │   │       │   │   └── vendor.txt
│   │       │   │       │   ├── standardized/
│   │       │   │       │   ├── contract-standardizer.ts
│   │       │   │       │   ├── index.ts
│   │       │   │       │   └── sample-contracts.ts
│   │       │   │       ├── package.json
│   │       │   │       └── README.md
│   │       │   └── Python /
│   │       │       ├── 01-Agentic_Loop/
│   │       │       │   ├── claims_intake/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── __main__.py
│   │       │       │   │   ├── budget.py
│   │       │       │   │   ├── client.py
│   │       │       │   │   ├── loop.py
│   │       │       │   │   ├── pricing.py
│   │       │       │   │   ├── run.py
│   │       │       │   │   ├── session.py
│   │       │       │   │   ├── system_prompt.py
│   │       │       │   │   ├── tools.py
│   │       │       │   │   └── tracer.py
│   │       │       │   ├── fixtures/
│   │       │       │   │   └── claims/
│   │       │       │   │       ├── claim_01_kitchen_fire.json
│   │       │       │   │       ├── claim_02_stolen_bike.json
│   │       │       │   │       ├── claim_03_water_damage.json
│   │       │       │   │       ├── claim_04_neighbor_injury.json
│   │       │       │   │       ├── claim_05_auto_collision.json
│   │       │       │   │       ├── claim_06_low_confidence_escalation.json
│   │       │       │   │       ├── claim_07_tree_falls_on_car.json
│   │       │       │   │       └── claim_08_minor_porch_damage.json
│   │       │       │   ├── tests/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── fakes.py
│   │       │       │   │   ├── test_antipatterns.py
│   │       │       │   │   ├── test_fixtures.py
│   │       │       │   │   ├── test_loop.py
│   │       │       │   │   └── test_tools.py
│   │       │       │   └── pyproject.toml
│   │       │       ├── 02-tools-and-audit/
│   │       │       │   ├── claims_intake/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── __main__.py
│   │       │       │   │   ├── budget.py
│   │       │       │   │   ├── client.py
│   │       │       │   │   ├── loop.py
│   │       │       │   │   ├── pricing.py
│   │       │       │   │   ├── run.py
│   │       │       │   │   ├── session.py
│   │       │       │   │   ├── system_prompt.py
│   │       │       │   │   ├── tools.py
│   │       │       │   │   └── tracer.py
│   │       │       │   ├── fixtures/
│   │       │       │   │   └── claims/
│   │       │       │   │       ├── claim_01_kitchen_fire.json
│   │       │       │   │       ├── claim_02_stolen_bike.json
│   │       │       │   │       ├── claim_03_water_damage.json
│   │       │       │   │       ├── claim_04_neighbor_injury.json
│   │       │       │   │       ├── claim_05_auto_collision.json
│   │       │       │   │       ├── claim_06_low_confidence_escalation.json
│   │       │       │   │       ├── claim_07_tree_falls_on_car.json
│   │       │       │   │       └── claim_08_minor_porch_damage.json
│   │       │       │   ├── tests/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── fakes.py
│   │       │       │   │   ├── test_antipatterns.py
│   │       │       │   │   ├── test_fixtures.py
│   │       │       │   │   ├── test_loop.py
│   │       │       │   │   └── test_tools.py
│   │       │       │   └── pyproject.toml
│   │       │       └── 03-dynamic-decomposition/
│   │       │           ├── claims_intake/
│   │       │           │   ├── __init__.py
│   │       │           │   ├── __main__.py
│   │       │           │   ├── budget.py
│   │       │           │   ├── client.py
│   │       │           │   ├── loop.py
│   │       │           │   ├── pricing.py
│   │       │           │   ├── run.py
│   │       │           │   ├── session.py
│   │       │           │   ├── system_prompt.py
│   │       │           │   ├── tools.py
│   │       │           │   └── tracer.py
│   │       │           ├── fixtures/
│   │       │           │   └── claims/
│   │       │           │       ├── claim_01_kitchen_fire.json
│   │       │           │       ├── claim_02_stolen_bike.json
│   │       │           │       ├── claim_03_water_damage.json
│   │       │           │       ├── claim_04_neighbor_injury.json
│   │       │           │       ├── claim_05_auto_collision.json
│   │       │           │       ├── claim_06_low_confidence_escalation.json
│   │       │           │       ├── claim_07_tree_falls_on_car.json
│   │       │           │       └── claim_08_minor_porch_damage.json
│   │       │           ├── tests/
│   │       │           │   ├── __init__.py
│   │       │           │   ├── fakes.py
│   │       │           │   ├── test_antipatterns.py
│   │       │           │   ├── test_fixtures.py
│   │       │           │   ├── test_loop.py
│   │       │           │   ├── test_run_backstop.py
│   │       │           │   └── test_tools.py
│   │       │           └── pyproject.toml
│   │       ├── lesson-06-custom-tools/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── index.ts
│   │       │   │   │   ├── tax-calculator.test.ts
│   │       │   │   │   ├── tax-calculator.ts
│   │       │   │   │   └── thinking-with-tools.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── api-validator.test.ts
│   │       │       │   │   ├── api-validator.ts
│   │       │       │   │   └── index.ts
│   │       │       │   ├── package.json
│   │       │       │   └── README.md
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── api-validator.ts
│   │       │           │   └── index.ts
│   │       │           ├── package.json
│   │       │           └── README.md
│   │       ├── lesson-07-structured-outputs/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── index.ts
│   │       │   │   │   ├── product-review-analyzer.ts
│   │       │   │   │   └── sample-reviews.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   ├── exercise/
│   │       │   │   ├── solution/
│   │       │   │   │   ├── src/
│   │       │   │   │   │   ├── index.ts
│   │       │   │   │   │   ├── meeting-analyzer.ts
│   │       │   │   │   │   └── sample-transcripts.ts
│   │       │   │   │   ├── package.json
│   │       │   │   │   └── README.md
│   │       │   │   └── starter/
│   │       │   │       ├── src/
│   │       │   │       │   ├── index.ts
│   │       │   │       │   ├── meeting-analyzer.ts
│   │       │   │       │   └── sample-transcripts.ts
│   │       │   │       ├── package.json
│   │       │   │       └── README.md
│   │       │   └── Python/
│   │       │       ├── 01-prune-tool-output/
│   │       │       │   ├── retail_context/
│   │       │       │   │   ├── prompts/
│   │       │       │   │   │   └── compression_prompt.md
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── __main__.py
│   │       │       │   │   ├── assemble.py
│   │       │       │   │   ├── case_facts.py
│   │       │       │   │   ├── client.py
│   │       │       │   │   ├── compressor.py
│   │       │       │   │   ├── evaluate.py
│   │       │       │   │   ├── pruner.py
│   │       │       │   │   ├── run.py
│   │       │       │   │   ├── tokens.py
│   │       │       │   │   └── transcript.py
│   │       │       │   ├── scripts/
│   │       │       │   │   └── generate_transcript.py
│   │       │       │   ├── tests/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── test_antipatterns.py
│   │       │       │   │   ├── test_assemble.py
│   │       │       │   │   ├── test_case_facts.py
│   │       │       │   │   ├── test_compressor.py
│   │       │       │   │   ├── test_pruner.py
│   │       │       │   │   ├── test_tokens.py
│   │       │       │   │   └── test_transcript.py
│   │       │       │   ├── pyproject.toml
│   │       │       │   └── README.md
│   │       │       ├── 02-case-facts-block/
│   │       │       │   ├── retail_context/
│   │       │       │   │   ├── prompts/
│   │       │       │   │   │   └── compression_prompt.md
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── __main__.py
│   │       │       │   │   ├── assemble.py
│   │       │       │   │   ├── case_facts.py
│   │       │       │   │   ├── client.py
│   │       │       │   │   ├── compressor.py
│   │       │       │   │   ├── evaluate.py
│   │       │       │   │   ├── pruner.py
│   │       │       │   │   ├── run.py
│   │       │       │   │   ├── tokens.py
│   │       │       │   │   └── transcript.py
│   │       │       │   ├── scripts/
│   │       │       │   │   └── generate_transcript.py
│   │       │       │   ├── tests/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── test_antipatterns.py
│   │       │       │   │   ├── test_assemble.py
│   │       │       │   │   ├── test_case_facts.py
│   │       │       │   │   ├── test_compressor.py
│   │       │       │   │   ├── test_pruner.py
│   │       │       │   │   ├── test_tokens.py
│   │       │       │   │   └── test_transcript.py
│   │       │       │   ├── pyproject.toml
│   │       │       │   └── README.md
│   │       │       ├── 03-compress-with-budget/
│   │       │       │   ├── retail_context/
│   │       │       │   │   ├── prompts/
│   │       │       │   │   │   └── compression_prompt.md
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── __main__.py
│   │       │       │   │   ├── assemble.py
│   │       │       │   │   ├── case_facts.py
│   │       │       │   │   ├── client.py
│   │       │       │   │   ├── compressor.py
│   │       │       │   │   ├── evaluate.py
│   │       │       │   │   ├── pruner.py
│   │       │       │   │   ├── run.py
│   │       │       │   │   ├── tokens.py
│   │       │       │   │   └── transcript.py
│   │       │       │   ├── scripts/
│   │       │       │   │   └── generate_transcript.py
│   │       │       │   ├── tests/
│   │       │       │   │   ├── __init__.py
│   │       │       │   │   ├── test_antipatterns.py
│   │       │       │   │   ├── test_assemble.py
│   │       │       │   │   ├── test_case_facts.py
│   │       │       │   │   ├── test_compressor.py
│   │       │       │   │   ├── test_pruner.py
│   │       │       │   │   ├── test_tokens.py
│   │       │       │   │   └── test_transcript.py
│   │       │       │   ├── pyproject.toml
│   │       │       │   └── README.md
│   │       │       └── 04-assemble-and-locate/
│   │       │           ├── retail_context/
│   │       │           │   ├── prompts/
│   │       │           │   │   └── compression_prompt.md
│   │       │           │   ├── __init__.py
│   │       │           │   ├── __main__.py
│   │       │           │   ├── assemble.py
│   │       │           │   ├── case_facts.py
│   │       │           │   ├── client.py
│   │       │           │   ├── compressor.py
│   │       │           │   ├── evaluate.py
│   │       │           │   ├── pruner.py
│   │       │           │   ├── run.py
│   │       │           │   ├── tokens.py
│   │       │           │   └── transcript.py
│   │       │           ├── scripts/
│   │       │           │   └── generate_transcript.py
│   │       │           ├── tests/
│   │       │           │   ├── __init__.py
│   │       │           │   ├── test_antipatterns.py
│   │       │           │   ├── test_assemble.py
│   │       │           │   ├── test_case_facts.py
│   │       │           │   ├── test_compressor.py
│   │       │           │   ├── test_pruner.py
│   │       │           │   ├── test_tokens.py
│   │       │           │   └── test_transcript.py
│   │       │           ├── pyproject.toml
│   │       │           └── README.md
│   │       ├── lesson-08-claude-skills/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── email-reviewer.ts
│   │       │   │   │   ├── index.ts
│   │       │   │   │   └── sample-emails.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── sample-code/
│   │       │       │   │   │   ├── clean.js
│   │       │       │   │   │   └── issues.js
│   │       │       │   │   ├── index.ts
│   │       │       │   │   └── js-reviewer.ts
│   │       │       │   ├── package.json
│   │       │       │   └── README.md
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── sample-code/
│   │       │           │   │   ├── clean.js
│   │       │           │   │   └── issues.js
│   │       │           │   ├── index.ts
│   │       │           │   └── js-reviewer.ts
│   │       │           ├── package.json
│   │       │           └── README.md
│   │       ├── lesson-09-mcp-integration/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── github-summarizer.ts
│   │       │   │   │   └── index.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── config/
│   │       │       │   │   │   └── mcp.config.ts
│   │       │       │   │   ├── sample-code/
│   │       │       │   │   │   ├── clean.js
│   │       │       │   │   │   ├── errors.js
│   │       │       │   │   │   └── issues.js
│   │       │       │   │   ├── code-reviewer.ts
│   │       │       │   │   ├── index.ts
│   │       │       │   │   └── sample-code.ts
│   │       │       │   ├── package.json
│   │       │       │   └── README.md
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── config/
│   │       │           │   │   └── mcp.config.ts
│   │       │           │   ├── sample-code/
│   │       │           │   │   ├── clean.js
│   │       │           │   │   ├── errors.js
│   │       │           │   │   └── issues.js
│   │       │           │   ├── code-reviewer.ts
│   │       │           │   ├── index.ts
│   │       │           │   └── sample-code.ts
│   │       │           ├── package.json
│   │       │           └── README.md
│   │       ├── lesson-10-multi-agent-orchestration/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── index.ts
│   │       │   │   │   └── research-orchestrator.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── index.ts
│   │       │       │   │   ├── sales-qualifier.ts
│   │       │       │   │   └── sample-prospects.ts
│   │       │       │   ├── package.json
│   │       │       │   └── README.md
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── index.ts
│   │       │           │   ├── sales-qualifier.ts
│   │       │           │   └── sample-prospects.ts
│   │       │           ├── package.json
│   │       │           └── README.md
│   │       ├── lesson-11-tdd-with-ai/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── auth.test.ts
│   │       │   │   │   ├── auth.ts
│   │       │   │   │   └── index.ts
│   │       │   │   ├── package.json
│   │       │   │   ├── README.md
│   │       │   │   └── tsconfig.json
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── index.ts
│   │       │       │   │   ├── shopping-cart.test.ts
│   │       │       │   │   └── shopping-cart.ts
│   │       │       │   ├── package.json
│   │       │       │   ├── README.md
│   │       │       │   ├── tdd-strategy.md
│   │       │       │   └── tsconfig.json
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── index.ts
│   │       │           │   ├── shopping-cart.test.ts
│   │       │           │   └── shopping-cart.ts
│   │       │           ├── package.json
│   │       │           ├── README.md
│   │       │           ├── tdd-strategy.md
│   │       │           └── tsconfig.json
│   │       ├── lesson-12-evaluating-agents/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── evaluators/
│   │       │   │   │   │   └── index.ts
│   │       │   │   │   ├── index.ts
│   │       │   │   │   ├── tip-agent.ts
│   │       │   │   │   ├── tip-calculator.ts
│   │       │   │   │   └── types.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   └── exercise/
│   │       │       ├── solution/
│   │       │       │   ├── src/
│   │       │       │   │   ├── evaluators/
│   │       │       │   │   │   └── index.ts
│   │       │       │   │   ├── index.ts
│   │       │       │   │   ├── sentiment-agent.ts
│   │       │       │   │   ├── sentiment-tool.ts
│   │       │       │   │   └── types.ts
│   │       │       │   ├── package.json
│   │       │       │   └── README.md
│   │       │       └── starter/
│   │       │           ├── src/
│   │       │           │   ├── evaluators/
│   │       │           │   │   └── index.ts
│   │       │           │   ├── index.ts
│   │       │           │   ├── sentiment-agent.ts
│   │       │           │   ├── sentiment-tool.ts
│   │       │           │   └── types.ts
│   │       │           ├── package.json
│   │       │           └── README.md
│   │       ├── lesson-13-computer-use/
│   │       │   ├── demo/
│   │       │   │   ├── src/
│   │       │   │   │   ├── action-handlers.ts
│   │       │   │   │   ├── computer-use-client.ts
│   │       │   │   │   ├── index.ts
│   │       │   │   │   └── types.ts
│   │       │   │   ├── package.json
│   │       │   │   └── README.md
│   │       │   ├── exercise/
│   │       │   │   ├── solution/
│   │       │   │   │   ├── src/
│   │       │   │   │   │   ├── action-handlers.ts
│   │       │   │   │   │   ├── form-agent.ts
│   │       │   │   │   │   ├── index.ts
│   │       │   │   │   │   └── types.ts
│   │       │   │   │   ├── package.json
│   │       │   │   │   └── README.md
│   │       │   │   └── starter/
│   │       │   │       ├── src/
│   │       │   │       │   ├── action-handlers.ts
│   │       │   │       │   ├── form-agent.ts
│   │       │   │       │   ├── index.ts
│   │       │   │       │   └── types.ts
│   │       │   │       ├── package.json
│   │       │   │       └── README.md
│   │       │   └── README.md
│   │       ├── project/
│   │       │   ├── starter/
│   │       │   │   ├── src/
│   │       │   │   │   ├── agents/
│   │       │   │   │   │   └── index.ts
│   │       │   │   │   ├── config/
│   │       │   │   │   │   └── mcp.config.ts
│   │       │   │   │   ├── prompts/
│   │       │   │   │   │   └── index.ts
│   │       │   │   │   ├── types/
│   │       │   │   │   │   ├── analysis-results.ts
│   │       │   │   │   │   ├── index.ts
│   │       │   │   │   │   └── report-types.ts
│   │       │   │   │   ├── utils/
│   │       │   │   │   │   ├── error-handler.ts
│   │       │   │   │   │   ├── index.ts
│   │       │   │   │   │   ├── logger.ts
│   │       │   │   │   │   ├── rate-limiter.ts
│   │       │   │   │   │   └── report-generator.ts
│   │       │   │   │   ├── main.ts
│   │       │   │   │   └── orchestrator.ts
│   │       │   │   ├── tests/
│   │       │   │   │   └── orchestrator.test.ts
│   │       │   │   ├── package-lock.json
│   │       │   │   ├── package.json
│   │       │   │   ├── README.md
│   │       │   │   └── tsconfig.json
│   │       │   └── README.md
│   │       ├── CODEOWNERS
│   │       ├── LICENSE.md
│   │       ├── package-lock.json
│   │       ├── package.json
│   │       └── README.md
│   └── README.md
├── 02-agentic-workflows/
│   ├── agent/
│   │   └── agent-basic-knowledge.md
│   ├── project/
│   │   ├── done/
│   │   ├── instructions/
│   │   │   ├── starter/
│   │   │   │   ├── phase_1/
│   │   │   │   │   ├── workflow_agents/
│   │   │   │   │   │   ├── __init__.py
│   │   │   │   │   │   └── base_agents.py
│   │   │   │   │   ├── action_planning_agent.py
│   │   │   │   │   ├── augmented_prompt_agent.py
│   │   │   │   │   ├── direct_prompt_agent.py
│   │   │   │   │   ├── evaluation_agent.py
│   │   │   │   │   ├── knowledge_augmented_prompt_agent.py
│   │   │   │   │   ├── rag_knowledge_prompt_agent.py
│   │   │   │   │   ├── README.md
│   │   │   │   │   └── routing_agent.py
│   │   │   │   ├── phase_2/
│   │   │   │   │   ├── workflow_agents/
│   │   │   │   │   │   ├── __init__.py
│   │   │   │   │   │   └── base_agents.py
│   │   │   │   │   ├── agentic_workflow.py
│   │   │   │   │   ├── Product-Spec-Email-Router.txt
│   │   │   │   │   └── README.md
│   │   │   │   └── README.md
│   │   │   ├── Agentic AI - points.md
│   │   │   ├── AI-Powered Agentic Workflow for Project Management - Phase 1 - Building your Agent Library.md
│   │   │   ├── AI-Powered Agentic Workflow for Project Management - Phase 2 - Implementing your Agentic Workflow.md
│   │   │   ├── project_overview.md
│   │   │   ├── README.md
│   │   │   └── requirements.txt
│   │   └── Send/
│   │       └── starter/
│   │           ├── phase_1/
│   │           │   ├── output_txt/
│   │           │   │   ├── output_action_planning_agent.txt
│   │           │   │   ├── output_augmented_prompt_agent.txt
│   │           │   │   ├── output_direct_prompt_agent.txt
│   │           │   │   ├── output_evaluation_agent.txt
│   │           │   │   ├── output_knowledge_augmented_prompt__agent.txt
│   │           │   │   ├── output_rag_knowledge_prompt_agent.txt
│   │           │   │   └── output_routing_agent.txt
│   │           │   ├── prints/
│   │           │   │   ├── action_planning_agent copy.png
│   │           │   │   ├── augmented_prompt_agent.png
│   │           │   │   ├── direct_prompt_agent.png
│   │           │   │   ├── evaluation_agent_pt1.png
│   │           │   │   ├── evaluation_agent_pt2.png
│   │           │   │   ├── knowledge_augmented_prompt_agent.png
│   │           │   │   ├── rag_knowlegde_prompt_agent.png
│   │           │   │   └── routing_agent.png
│   │           │   ├── workflow_agents/
│   │           │   │   ├── __init__.py
│   │           │   │   └── base_agents.py
│   │           │   ├── action_planning_agent.py
│   │           │   ├── augmented_prompt_agent.py
│   │           │   ├── direct_prompt_agent.py
│   │           │   ├── evaluation_agent.py
│   │           │   ├── import_test.py
│   │           │   ├── knowledge_augmented_prompt_agent.py
│   │           │   ├── rag_knowledge_prompt_agent.py
│   │           │   ├── README.md
│   │           │   └── routing_agent.py
│   │           ├── phase_2/
│   │           │   ├── output_txt/
│   │           │   │   └── output_agentic_workflow.txt
│   │           │   ├── print/
│   │           │   │   ├── agentic_workflow_example_print_1.png
│   │           │   │   └── agentic_workflow_example_print_2.png
│   │           │   ├── workflow_agents/
│   │           │   │   ├── __init__.py
│   │           │   │   └── base_agents.py
│   │           │   ├── agentic_workflow.py
│   │           │   ├── generate_map.py
│   │           │   ├── Product-Spec-Email-Router.txt
│   │           │   └── README.md
│   │           ├── test/
│   │           │   └── test
│   │           └── README.md
│   ├── study_files/
│   │   ├── deep-dive-1-agentic-workflow-fundamentals.ipynb
│   │   ├── deep-dive-2-prompt-chaining-with-agents.ipynb
│   │   ├── deep-dive-3-routing.ipynb
│   │   ├── deep-dive-4-parallelization.ipynb
│   │   ├── deep-dive-5-evaluator-optimizer.ipynb
│   │   └── deep-dive-6-orchestrator-workers.ipynb
│   ├── udacity_files/
│   │   ├── class_01-agentic.py
│   │   ├── class_02-chaining-prompt.py
│   │   ├── class_03-example_chaining.py
│   │   ├── class_04-routing.py
│   │   ├── class_05-example_routing.py
│   │   ├── class_06-evaluator optimizer.py
│   │   ├── class_06-Parallelization.py
│   │   └── class_07-orchestrator.py
│   └── README.md
├── 03-agentic-building-agents/
│   ├── agent/
│   ├── project/
│   │   ├── done/
│   │   └── instructions/
│   ├── study_files/
│   ├── udacity_files/
│   └── README.md
├── 04-unsupervised-learning/
│   ├── agent/
│   ├── project/
│   │   ├── done/
│   │   └── instructions/
│   ├── study_files/
│   │   ├── deep-dive-1-kmeans-and-feature-scaling.ipynb
│   │   ├── deep-dive-2-hierarchical-clustering.ipynb
│   │   ├── deep-dive-3-dbscan-density-clustering.ipynb
│   │   ├── deep-dive-4-gmm-and-cluster-validation.ipynb
│   │   ├── deep-dive-5-pca-dimensionality-reduction.ipynb
│   │   ├── deep-dive-6-random-projection.ipynb
│   │   └── deep-dive-7-independent-component-analysis.ipynb
│   ├── udacity_files/
│   │   ├── Changing K - Solution.ipynb
│   │   ├── DBSCAN Notebook [SOLUTION].ipynb
│   │   ├── Feature Scaling - Solution.ipynb
│   │   ├── GMM Clustering and Cluster Validation Lab [SOLUTION].ipynb
│   │   ├── GMM_Clustering_Validation_with_Silhouette_Coefficient_Solution.ipynb
│   │   ├── Hierarchical Clustering Lab [SOLUTION].ipynb
│   │   ├── Independent Component Analysis Lab [SOLUTION].ipynb
│   │   ├── Interpret_PCA_Results_Solution.ipynb
│   │   ├── PCA_1_Solution.ipynb
│   │   ├── PCA_Mini_Project_Solution.ipynb
│   │   └── Random_Projection_Solution.ipynb
│   └── README.md
├── CLAUDE.md
├── generate_map.py
└── README.md
```

<!--
Copy and paste the code block above directly into your README.md under the "## Structure" section.
-->
