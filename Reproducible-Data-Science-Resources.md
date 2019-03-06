What do other people recommend for reproducible data science?

[5 Easy Steps to Make Your Data Science Project Reproducible][5easy]:
1. A Good Project Structure: Here they actually recommend [cookiecutter-data-science], which was the original basis of [cookiecutter-easydata]
2. Make Use of Virtual Environments: Done. See `make create_environment`, `make requirements`
3. Follow Best Practices while Coding: They mention pep8 and the `logging` module. We do try and make use of both, though we don't mention them specifically
4. Documentation, Documentation, Documentation: Yep. Hooks are there, though it hasn't made it to the tutorial yet. This will be part of the **Reproducible Results** section
5. Automation: They specifically mention using a `Makefile`, which we do. We also make use of a `workflow` module, thought we don't yet get into the more advanced workflow libraries

[5easy]: https://medium.com/opex-analytics/5-easy-steps-to-make-your-data-science-project-reproducible-6254ab36c365
[cookiecutter-easydata]: https://github.com/hackalog/cookiecutter-easydata
[cookiecutter-data-science]: https://github.com/drivendata/cookiecutter-data-science