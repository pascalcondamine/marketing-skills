# Marketing skills for Claude

Two skills I use every week to write my articles and posts with Claude. I built them for my own content, then removed everything specific to me so anyone can use them.

*Version française plus bas.*

## The skills

**[article-pipeline](article-pipeline/)** (English). Takes one blog article from topic to publication: pre-research, an interview of the author, SEO and GEO research, outline, draft, fact check and voice check by a reviewer who did not write the text, a second opinion from another model, visuals, spin-offs and publication. The author keeps three decisions (topic, outline, final version). Comes with a voice profile template and SEO/GEO rules.

**[ecrire-sans-sonner-ia](ecrire-sans-sonner-ia/)** (French). 28 rules to write French text that does not sound AI-generated, applied from the first draft. For English text, use Humanizer (see Credits). Adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

The two work together: the pipeline calls the writing rules at every drafting step.

## Install

**Claude Code.** Copy the whole skill folder (with its `references/` folder) into `~/.claude/skills/` (for all your projects) or `.claude/skills/` in a project.

**Claude apps.** Zip a skill folder and upload it in the Skills section of your settings.

Then ask Claude for an article, or to write or review a text: the skill loads when the request matches its description.

## Credits

- Wikipedia editors of [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup), for the "Signs of AI writing" guide that the writing rules adapt.
- [Humanizer](https://github.com/blader/humanizer) by blader, which rewrites existing text from the same source. I use it as a final pass.

## License

MIT. Use, adapt and share. Feedback and pull requests welcome.

---

# Skills marketing pour Claude

Deux skills que j'utilise chaque semaine pour écrire mes articles et mes posts avec Claude. Je les ai construits pour mes propres contenus, puis j'ai retiré tout ce qui m'était propre pour que chacun puisse s'en servir.

**[article-pipeline](article-pipeline/)** (en anglais) : un article de blog du sujet à la publication, avec l'auteur interviewé au départ et des relectures faites par un agent qui n'a pas écrit le texte.

**[ecrire-sans-sonner-ia](ecrire-sans-sonner-ia/)** (en français) : 28 règles pour qu'un texte français ne sonne pas IA, appliquées dès le premier jet. Adaptées de la page Wikipédia « Signs of AI writing ».

Installation : copier le dossier entier du skill (avec son sous-dossier `references/`) dans `~/.claude/skills/` pour Claude Code, ou l'importer zippé dans la section Skills des réglages de Claude. Licence MIT.
