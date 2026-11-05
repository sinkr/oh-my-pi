Propose conventional commit for staged changes.

{% if user_context %}
User context:
{{user_context}}
{% endif %}

{% if changelog_targets %}
For changelog targets: MUST call propose_changelog.
{{changelog_targets}}
{% endif %}

{% if existing_changelog_entries %}
## Existing Unreleased Changelog Entries
May remove listed entries via propose_changelog `deletions`.
{% for entry in existing_changelog_entries %}
### {{ entry.path }}
{% for section in entry.sections %}
{{ section.name }}:
{% for item in section.items %}
- {{ item }}
{% endfor %}
{% endfor %}
{% endfor %}
{% endif %}

Inspect staged changes with git_* tools and finish immediately with propose_commit.
