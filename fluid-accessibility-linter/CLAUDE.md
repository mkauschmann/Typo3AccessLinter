# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Development Commands

### Building the Plugin
```bash
./gradlew buildPlugin     # Build the plugin (output in build/distributions/)
./gradlew clean           # Clean build artifacts
./gradlew runIde          # Run PhpStorm with the plugin loaded for testing
./gradlew build           # Run a complete build including tests
```

### Testing
```bash
./gradlew test            # Run unit tests (currently no tests exist)
./gradlew runIde          # Test interactively - open test-templates/sample-with-issues.html
```

### Java Requirements
- Source/Target: Java 17
- IntelliJ Platform: Version 2023.3 (IC - IntelliJ Community)
- Build range: 233.0 to 251.*

## Architecture Overview

This is a PhpStorm/IntelliJ IDEA plugin for TYPO3 Fluid template accessibility linting. The plugin architecture follows the IntelliJ Platform SDK patterns:

### Core Components

1. **Language Definition** (`com.typo3.fluid.linter`)
   - `FluidLanguage`: Defines the Fluid language for IntelliJ
   - `FluidFileType`: Associates .html files with Fluid language
   - `FluidParserDefinition`: Basic parser setup for the language
   - `FluidParser`, `FluidLexerAdapter`, `FluidTokenTypes`: Parsing infrastructure

2. **Inspections** (`com.typo3.fluid.linter.inspections`)
   - Each inspection extends `LocalInspectionTool`
   - Pattern-based detection using regex matchers
   - Current inspections:
     - `MissingAltTextInspection`: Detects `<img>` and `<f:image>` without alt attributes
     - `InvalidListStructureInspection`: Validates `<ul>`/`<ol>` contain only `<li>` children

3. **Quick Fixes**
   - Embedded as inner classes in inspections
   - Implement `LocalQuickFix` interface
   - Provide automatic corrections for detected issues

### Plugin Registration

All components are registered in `src/main/resources/META-INF/plugin.xml`:
- File type and language associations
- Inspection configurations with severity levels
- Group organization ("Fluid Accessibility")

## Key Design Patterns

1. **Visitor Pattern**: Inspections use `PsiElementVisitor` to traverse file content
2. **Regex-based Detection**: Pattern matching for HTML/Fluid syntax rather than full AST parsing
3. **Problem Registration**: Issues reported through `ProblemsHolder` with location, message, and fixes

## Adding New Inspections

1. Create class extending `LocalInspectionTool` in `com.typo3.fluid.linter.inspections` package
2. Implement pattern matching logic in `buildVisitor()` - use regex patterns to detect issues
3. Register in `plugin.xml` under `<localInspection>` with:
   - `language="HTML"` 
   - `groupName="Fluid Accessibility"`
   - Appropriate severity level (WARNING/ERROR)
4. Include `LocalQuickFix` inner class if automatic fixes are possible
5. Test with sample files in `test-templates/`

## Fluid-Specific Handling

The plugin recognizes both standard HTML and Fluid ViewHelper syntax:
- HTML tags: `<img>`, `<ul>`, `<ol>`, `<li>`
- Fluid ViewHelpers: `<f:image>`, `<f:for>`, `<f:if>`, etc.
- Namespace: `xmlns:f="http://typo3.org/ns/TYPO3/CMS/Fluid/ViewHelpers"`

Control flow ViewHelpers that don't generate HTML are allowed as direct children of lists:
- `f:for`, `f:if`, `f:else`, `f:then`, `f:switch`, `f:case`, `f:defaultCase`
- `f:groupedFor`, `f:cycle`, `f:variable`, `f:alias`, `f:comment`, `f:spaceless`
- `f:cObject`, `f:debug`, `f:render`, `f:section`, `f:layout`

## Common Issues and Fixes

**PSI Inconsistency Error**: If users encounter `commitDocument() left PSI inconsistent` errors when pressing Enter in Fluid files, this has been fixed by:
1. Proper lexer tokenization with distinct token types (whitespace, comments, tags, variables)
2. Parser that correctly handles token streams
3. File class that properly overrides `isWritable()` method

## Test File Location

The plugin includes a comprehensive test template at `test-templates/sample-with-issues.html` that demonstrates:
- Various accessibility issues that should be detected
- Valid Fluid patterns that should not trigger warnings
- All supported Fluid ViewHelpers in list contexts

## Current Feature Scope (v1.0.0)

The plugin currently implements two core inspections:
1. **MissingAltTextInspection**: Detects missing alt attributes on `<img>` and `<f:image>` tags
2. **InvalidListStructureInspection**: Validates proper HTML list structure (`<ul>`/`<ol>` containing only `<li>` or allowed Fluid control flow ViewHelpers)