# AI Agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alhasanmolla/AI_Agent/blob/main/pytorch_training_pipeline_using_nn_module.ipynb)
[![GitHub repository](https://img.shields.io/badge/GitHub-alhasanmolla%2FAI--Agent-blue)](https://github.com/alhasanmolla/AI-Agent)

A personal portfolio and machine-learning workspace by **Al Hasan**. The repository combines a responsive Next.js portfolio website with PyTorch and Optuna experiments, including breast-cancer classification and transformer-based language generation.

## Contents

- **[Portfolio website](#portfolio-website)** - A single-page responsive profile built with Next.js, React, Tailwind CSS, and Framer Motion.
- **[Breast-cancer PyTorch pipeline](#breast-cancer-pytorch-pipeline)** - Data preparation, neural-network training, Optuna tuning, and model evaluation.
- **[Language-model experiment](#language-model-experiment)** - Transformer and text-generation experiments using PyTorch.

## Portfolio Website

The portfolio presents professional information through dedicated sections:

- Hero introduction and primary calls to action
- Experience, education, certifications, and profile summary
- Filterable project showcase
- Skill categories and proficiency indicators
- Contact details and a client-side message form
- Responsive desktop and mobile navigation
- System-aware and manually controlled dark mode

### Technology

| Area | Technology |
| --- | --- |
| Framework | Next.js / React |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Icons | React Icons |
| Machine learning | PyTorch, Optuna, NumPy, pandas, scikit-learn |
| Data visualization | Matplotlib, seaborn |

### Project Structure

```text
AI-Agent/
├── components/                    # Reusable portfolio sections and layout
│   ├── About.js
│   ├── Contact.js
│   ├── Footer.js
│   ├── Hero.js
│   ├── Layout.js
│   ├── Navbar.js
│   ├── Projects.js
│   └── Skills.js
├── pages/
│   ├── _app.js                    # Global application layout
│   └── index.js                   # Portfolio page composition
├── styles/
│   └── globals.css                # Tailwind and global styles
├── LanguageModel.ipynb            # Transformer language-model experiments
├── pytorch_training_pipeline_using_nn_module.ipynb
└── tailwind.config.js
```

## Breast-Cancer PyTorch Pipeline

[`pytorch_training_pipeline_using_nn_module.ipynb`](pytorch_training_pipeline_using_nn_module.ipynb) contains an end-to-end classification workflow:

1. Loads the breast-cancer dataset.
2. Performs train/test splitting and feature scaling.
3. Encodes labels and converts data into PyTorch tensors.
4. Defines feed-forward neural-network architectures.
5. Searches hyperparameters with Optuna.
6. Retrains the best model and evaluates classification performance.

The notebook is designed for Google Colab and can be opened directly with the Colab badge at the top of this README.

### Typical workflow

- Install notebook dependencies.
- Load the dataset and inspect its shape and labels.
- Run the training and Optuna objective cells.
- Review the best hyperparameters and evaluation output.
- Reproduce the final model using the reported configuration.

The notebook currently includes experimental and final-product cells. Some cells are commented out to document earlier approaches and can be removed or retained while iterating.

## Language-Model Experiment

[`LanguageModel.ipynb`](LanguageModel.ipynb) demonstrates PyTorch language-model concepts, including:

- Positional encoding
- Attention and transformer configuration
- Text preparation and tokenization experiments
- Training and text-generation code
- Small-language-model experiments on a custom text corpus

Open the notebook in Google Colab or Jupyter to run and modify the examples.

## Running the Portfolio

### Prerequisites

- Node.js 14 or later
- npm or yarn
- A Next.js project setup with the dependencies used by the components

### Install dependencies

From the repository root:

```bash
npm install next react react-dom tailwindcss postcss autoprefixer framer-motion react-icons
```

Create the standard Next.js scripts in `package.json` before running the site:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

Then start the development server:

```bash
npm run dev
```

Open `http://localhost:3000`.

> **Note:** This repository is missing `package.json` and a committed lockfile. The dependency and script commands above are required to make the website reproducible.

## Customization

Most portfolio content is maintained directly in the React components:

| Content | File |
| --- | --- |
| Introduction and call-to-action | `components/Hero.js` |
| Profile, experience, education, and certifications | `components/About.js` |
| Projects and category filters | `components/Projects.js` |
| Skills and proficiency levels | `components/Skills.js` |
| Contact information and form | `components/Contact.js` |
| Navigation and dark mode | `components/Navbar.js` |
| Social links and footer | `components/Footer.js` |
| Tailwind colors | `tailwind.config.js` |
| Document metadata | `components/Layout.js` |

Replace placeholder links, phone numbers, email addresses, resume paths, and profile/project images before publishing.

## Running the Notebooks

### Google Colab

Open either notebook directly in Colab using the badge or upload the `.ipynb` file to Colab.

The PyTorch notebook requires packages such as:

- `torch`
- `numpy`
- `pandas`
- `optuna`
- `matplotlib`
- `scikit-learn`

Install these in the notebook environment if they are not already available.

### Jupyter

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter torch numpy pandas optuna matplotlib scikit-learn seaborn
jupyter notebook
```

For GPU acceleration, install a PyTorch build matching the available CUDA or other accelerator support.

## Deployment

The Next.js portfolio can be deployed on Vercel, Netlify, or another platform that supports Next.js. Deploy the repository root and ensure `package.json` is restored before building.

Example with Vercel:

```bash
npx vercel
```

## Known Repository Notes

- Several project, social, phone, email, and image values are placeholders.
- The contact form currently simulates submission and does not send messages to a backend.
- `public/resume.pdf` is referenced but is not currently included.
- The repository does not include a package manifest or lockfile for the website.
- No license file is currently included.

## Contributing

Contributions are welcome. Before submitting a change:

1. Fork the repository.
2. Create a focused feature or fix branch.
3. Test the Next.js site and affected notebook cells.
4. Keep README setup instructions synchronized with the code.
5. Open a pull request with a clear summary and verification steps.

## Author

**Al Hasan**

- GitHub: [@alhasanmolla](https://github.com/alhasanmolla)
- Repository: [AI-Agent](https://github.com/alhasanmolla/AI-Agent)
