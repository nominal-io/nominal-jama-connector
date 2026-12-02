{{ objname | escape | underline }}

.. currentmodule:: {{ module }}

{#- An enum's values have no docstrings, so they are listed with undoc-members. #}
.. autoclass:: {{ objname }}
   :members:
{%- if "__members__" in members %}
   :undoc-members:
{%- endif %}

Jama Connect® is a registered trademark of Jama Software, Inc.
