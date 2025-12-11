# Book Twins Jinja Template

This project provides a ready-to-use Jinja template for building a "My Book Twins" webpage, designed according to a modern Figma layout.

## Files Included

- `index.j2` - Main Jinja template for the webpage
- `context.json` -Sample JSON file with example content
- `styles.css` - Custom CSS for styling the page

### Render the template using jinja-cli:

```bash
pipx run jinja-cli -d context.json index.j2 > index.html
```

This will generate an `index.html` file that you can open in your browser.
