# Publishing

```bash
gh repo create Jenpo/fxpeek-google-sheets-fx-formula --public --description "Google Sheets historical exchange-rate formula examples using FXpeek API and CSV links."
git init
git add README.md docs/index.html LICENSE PUBLISHING.md
git commit -m "Publish Google Sheets FX formula examples"
git branch -M main
git remote add origin git@github.com:Jenpo/fxpeek-google-sheets-fx-formula.git
git push -u origin main
gh api repos/Jenpo/fxpeek-google-sheets-fx-formula/pages -X POST -f source.branch=main -f source.path=/docs
```
