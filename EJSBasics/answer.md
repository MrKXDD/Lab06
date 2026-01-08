1. In one sentence: What does res.render(view, data) do?

    Ans:It renders an EJS view

2. What is the difference between <%= %> and <%- %>?

    Ans:
    <%= %> outputs escaped HTML (protects against XSS by converting < to &lt;, etc.).

    <%- %> outputs unescaped/raw HTML (renders HTML tags as-is).

3. Where does Express look for EJS templates (folder path)?

    Ans:Express looks for EJS templates in the views/ directory at the root of the project