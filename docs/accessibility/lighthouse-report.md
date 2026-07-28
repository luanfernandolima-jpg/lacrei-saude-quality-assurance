# Accessibility and Performance Report - Lighthouse

## Overview

| Environment | Staging |
|---|---|
| Browser | Chrome |
| Tool | Lighthouse |
| Date | 28/07/2026 |

---

# Page: Registration

## Test Environment

| Item | Description |
|---|---|
| Device | iPhone 12 Pro (390 x 844) |

## Results

| Metric | Score |
|---|---:|
| Performance | 50 |
| Accessibility | 90 |
| Best Practices | 73 |

## Evidence

![Registration Lighthouse](../../evidence/accessibility/cadastro-lighthouse.png)

## Analysis

### Performance - 50

The Performance score indicates that the page has loading optimization opportunities.

Main observations:

- High loading time impact from page resources.
- JavaScript execution may affect rendering performance.

Suggested improvements:

- Optimize images.
- Reduce and modularize JavaScript files.
- Use `async` and `defer` when applicable.
- Implement caching and lazy loading.

### Accessibility - 90

The application presents a good accessibility level, however some improvements were identified:

- Missing form labels.
- Invalid or unnecessary ARIA attributes.

Suggested improvements:

- Associate labels correctly with form fields.
- Review ARIA attributes.
- Improve compatibility with assistive technologies.

### Best Practices - 73

Identified improvements:

- Third-party cookies.
- Console errors.
- Issues reported by Chrome DevTools.

## Conclusion

The page is functional, but improvements are recommended mainly in Performance and Best Practices to provide a better user experience.

---

# Page: Post Registration

## Test Environment

| Item | Description |
|---|---|
| Device | iPhone 12 Pro (390 x 844) |

## Results

| Metric | Score |
|---|---:|
| Performance | 41 |
| Accessibility | 90 |
| Best Practices | 77 |

## Evidence

![Post Registration Lighthouse](../../evidence/accessibility/pos-cadastro-lighthouse.png)

## Analysis

### Performance - 41

The score indicates significant opportunities for improvement in page loading and resource optimization.

Suggested improvements:

- Optimize static resources.
- Reduce JavaScript complexity.
- Improve caching strategies.
- Apply lazy loading where applicable.

### Accessibility - 90

The page has a good accessibility score, but some improvements are required:

- Review missing labels.
- Adjust ARIA attributes.
- Ensure better compatibility with assistive technologies.

### Best Practices - 77

Identified opportunities:

- Fix console errors.
- Review third-party resources.
- Resolve Lighthouse and Chrome DevTools warnings.

## Conclusion

The page is functional, but performance improvements are recommended to provide a faster and more stable experience.

---

# Page: Healthcare Professional Search

## Test Environment

| Item | Description |
|---|---|
| Device | Desktop |
| Resolution | 1920 x 1080 |

## Results

| Metric | Score |
|---|---:|
| Performance | 77 |
| Accessibility | 96 |
| Best Practices | 77 |

## Evidence

![Healthcare Professional Search Lighthouse](../../evidence/accessibility/busca-profissional-lighthouse.png)

## Analysis

### Performance - 77

The page presents good performance, but some optimizations can improve loading speed.

Suggested improvements:

- Optimize static files.
- Reduce CSS and JavaScript size.
- Improve caching.

### Accessibility - 96

The page achieved an excellent accessibility score.

Minor improvements:

- Review Lighthouse warnings.
- Ensure semantic HTML usage.
- Validate ARIA implementation.

### Best Practices - 77

Suggested improvements:

- Fix browser console errors.
- Review third-party resources.
- Resolve DevTools issues.

## Conclusion

The page demonstrates a good quality level, especially regarding accessibility. Further improvements in performance and technical best practices can increase overall application quality.