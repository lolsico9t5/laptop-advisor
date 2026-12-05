# LaptopAdvisor

Tell LaptopAdvisor what you’ll use your laptop for and how much you want to spend. It searches a catalog of 30 laptops, recommends up to three, and explains trade-offs such as battery life, weight, and operating system. The catalog uses synthetic specs, reviews, and USD prices for demonstration.

[Watch the recorded demo](submission/video/demo.mp4) · [Run it locally](#run-it-locally) · [Explore the catalog](agent/data/laptops.json)

![LaptopAdvisor recommending two laptops to a student, with the selected search tool and its confidence shown beside the conversation](submission/article/img/demo.png)

## Try a question

| Ask LaptopAdvisor | What you can learn |
| --- | --- |
| “I’m starting university. What would you recommend for $800 or less?” | See a shortlist matched to student use and ranked by catalog rating. |
| “Which is easier to carry, the MacBook Air 15 M3 or the Dell XPS 15 OLED?” | Compare both models side by side, including weight, battery life, and price. |
| “Which laptops cost $500 or less?” | Browse the highest-rated models within a price limit. |
| “Tell me about the LG Gram 17 2024.” | Read one model’s specs and review summary. |

## Run it locally

Start with Git and Python 3.10–3.13. Choose where the chat model and the tool selector will run during setup. For Amazon Bedrock, use AWS credentials with access to your chosen model. The AWS User Group Madurai hosted option requires a group API key. For a fully local setup, the kit supports Ollama for chat and a local Strands Decider model. [Hardware and provider options](docs/OPTIONS.md)

```sh
git clone https://github.com/lolsico9t5/laptop-advisor.git
cd laptop-advisor
```

**macOS or Linux**

```sh
sh kit venv
sh kit setup
sh kit demo
```

**Windows PowerShell**

```powershell
.\kit.cmd venv
.\kit.cmd setup
.\kit.cmd demo
```

Open [the local demo](http://localhost:8501) and try a question from the table. The decision panel shows which tool the selector chose, its confidence, and how long the decision took.

## How a request becomes a recommendation

Strands Decider 2B reads the message and recent conversation to decide **which tool fits the request**. Its choices are `search_laptops`, `compare_laptops`, `filter_by_budget`, `get_laptop_details`, and `none`.

When a specific tool scores at least 0.60, the agent receives just that tool. For lower-confidence decisions or a `none` result, the chat model retains access to all four. The tools look up catalog facts, and the chat model uses them to explain the recommendation. The Bedrock configuration uses Amazon Nova Pro by default.

To reuse the pattern, give each Strands tool a one-line description and pass the tool list to `ToolSelector`. It builds the choices from those descriptions. [Reusable selector](decider_kit/patterns/tool_selection.py) · [LaptopAdvisor configuration](agent/decision.py) · [Chat implementation](agent/agent.py)

## Tool-selection benchmark

The saved run compared two models on 15 labeled test prompts using the AWS User Group Madurai hosted service. Strands Decider made a routing decision about 5.5× faster at the median. Qwen selected the expected tool on one more prompt.

| Routing metric | Strands Decider 2B | Qwen3.5-4B |
| --- | ---: | ---: |
| Correct tool selections | 12 / 15 | 13 / 15 |
| Median decision time | 1.79 s | 9.83 s |
| 95th-percentile decision time | 1.96 s | 9.97 s |

Two of the Decider’s three misses were price-only questions that it routed to use-case search. All three fell below the app’s 0.60 cutoff, where the chat model can still choose among all four tools. [Benchmark results](submission/bench/results.json) · [Evaluation prompts](agent/eval_cases.jsonl)

## Test and deploy

Run these commands from the repository root after setup. In PowerShell, use `.\kit.cmd` in place of `sh kit`.

| Task | Command |
| --- | --- |
| Run the test suite | `sh kit test` |
| Repeat the routing benchmark on the test split | `sh kit bench --split test` |
| Install the deployment tools | `sh kit tools install deploy` |
| Deploy to Amazon Bedrock AgentCore Runtime | `sh kit deploy` |
| Try the deployed agent | `sh kit invoke "Which laptops cost 500 dollars or less?"` |
| Remove the AWS deployment | `sh kit destroy` |

Deployment requires AWS credentials, Bedrock model access, and a Decider endpoint reachable from AWS. If you developed with a local Decider, configure `DEPLOY_DECIDER_URL` and its API key before deploying. [Configuration example](.env.example)

## Credits and license

Built with the AWS User Group Madurai Strands Decider hackathon kit. The LaptopAdvisor agent and catalog live in [`agent/`](agent/). The user group provides the reusable library, demo UI, and tooling. [AWS User Group Madurai](https://github.com/awsugmdu) · [Strands Decider](https://github.com/strands-labs/strands-decider)

Released under the [Apache License 2.0](LICENSE). [Third-party notices](NOTICE)

`#strands-decider-2b` · `#tool-selection`
