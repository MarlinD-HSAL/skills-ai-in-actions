## Step 1: Introduction to AI Actions

In this exercise, you'll learn to integrate GitHub Copilot into your GitHub Actions workflows. Let's start with understanding the key concepts and then create your first AI-powered workflow!

### 📖 Theory: GitHub Copilot in Actions

#### 🤖 What is GitHub Copilot CLI?

GitHub Copilot CLI lets you use Copilot models from scripts and GitHub Actions. The [`actions/ai-inference`](https://github.com/actions/ai-inference) action runs prompts through the Copilot CLI.

#### ⚙️ How GitHub Actions work with Copilot

Copilot CLI can authenticate in GitHub Actions using the built-in `GITHUB_TOKEN`:

- 🔑 **Authentication**: Set `COPILOT_GITHUB_TOKEN` to the workflow's `GITHUB_TOKEN`. Some accounts or organizations may require a Copilot-enabled personal access token instead.

- 🔐 **Permission**: The `copilot-requests: write` permission lets `GITHUB_TOKEN` make Copilot requests. Organization repositories must also allow Copilot CLI usage billed to the organization.

- 🛠️ **Setup**: Copilot CLI is not preinstalled on GitHub-hosted runners, so install it before running the inference action.

For personal repositories, or if your organization doesn't allow Copilot requests with `GITHUB_TOKEN`, create a fine-grained personal access token with the **Copilot Requests** permission and save it as the `COPILOT_GITHUB_TOKEN` Actions secret. The workflow uses that secret when available and otherwise falls back to `GITHUB_TOKEN`.

> [!TIP]
>
> Want to dive deeper? Check out these resources:
>
> - 📖 [Automating tasks with Copilot CLI and GitHub Actions](https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-with-actions)
> - ⚙️ [Using Copilot CLI in GitHub Actions with GITHUB_TOKEN](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli-in-actions)

### ⌨️ Activity: Create Your First AI Workflow

Now that you understand the concepts, let's put them into practice! Open a new tab of this repository to follow these steps.

Let's create a simple workflow that we can trigger manually from the GitHub UI.

1. Navigate to the `Code` tab of your repository. Then into `.github/workflows/` directory.

1. Click `Add File` and create a new workflow file named

   ```text
   ask-ai.yml
   ```

1. Start by adding the workflow name, manual event trigger and required permission:

   ```yaml
   name: Ask AI
   on:
     workflow_dispatch:

   permissions:
     copilot-requests: write
   ```

   > ❗ **Caution:** Copy the contents as provided, as this exact workflow name (`Ask AI`) is required to progress to next steps of this exercise.

1. Now we'll add a job that uses the AI inference action.

   In this simple scenario, we'll ask the AI a simple hardcoded question and display the response in the workflow summary:

   ```yaml
   jobs:
     ask-ai:
       runs-on: ubuntu-latest

       steps:
         - name: Set up Node.js
           uses: actions/setup-node@v6
           with:
             node-version: '24'

         - name: Install Copilot CLI
           run: npm install -g @github/copilot

         - name: AI Inference
           id: ai-response
           uses: actions/ai-inference@v3
           with:
             prompt: |
               Give me a programming joke.
           env:
             COPILOT_GITHUB_TOKEN: {% raw %}${{ secrets.COPILOT_GITHUB_TOKEN || github.token }}{% endraw %}

         - name: Display AI Response
           env:
             RESPONSE_FILE: {% raw %}${{ steps.ai-response.outputs.response-file }}{% endraw %}
           run: |
             echo "## 🤖 AI Response" >> "$GITHUB_STEP_SUMMARY"
             echo "" >> "$GITHUB_STEP_SUMMARY"
             cat "$RESPONSE_FILE" >> "$GITHUB_STEP_SUMMARY"
   ```

   > ❗ **Caution:** Be mindful of YAML formatting! GitHub's file editor will show red underlines for certain YAML errors.

1. Commit the workflow file directly to the `main` branch.

### ⌨️ Activity: Test Your AI Workflow

Now let's test the workflow you just created to see AI in action!

1. Navigate to the **Actions** tab in your repository.

1. In the left sidebar, look for the **Ask AI** workflow in the workflow list and click on it.

1. Click the **Run workflow** button, keep the default branch selected, and click the green **Run workflow** button to trigger it.

   <img width="900" alt="run workflow manual trigger" src="https://github.com/user-attachments/assets/89d96ce7-ca5e-4f5f-b8d0-25ebd5cdc4d6" />

1. Wait for the workflow to complete and check the workflow run summary to see the AI's response displayed in a nicely formatted way.

1. As your workflow completes successfully, Mona will automatically prepare the next step in your learning journey!

<details>
<summary>Having trouble? 🤷</summary><br/>

- **Workflow fails to run**: Ensure the workflow is complete and properly yaml formatted, if it's not then:
  - Find the issue in the workflow and commit the changes again to `main` branch
  - Try running the workflow again
- **No AI response**: Make sure the `id: ai-response` is set on the AI Inference step and referenced correctly in the Display step
- **Permission errors**: Check that `copilot-requests: write` is configured and that your account or organization allows Copilot CLI use in Actions
- **Copilot authentication errors**: Verify `COPILOT_GITHUB_TOKEN` is set to an authorized token
- **Action not found**: Verify you're using the exact action name: `actions/ai-inference@v3`

</details>
