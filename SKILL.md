---
name: doc-extract
displayName: Doc Extract
description: >
  Extract text, tables, images, and content from Word documents (.doc/.docx) using the MinerU document processing engine. This skill pulls out specific content elements from Microsoft Word files, enabling targeted retrieval of text blocks, table data, embedded images, headers, footers, and metadata.

  Synonyms and variations: Word document content extractor, docx text extraction, Word file data extraction, extract tables from Word, pull content from .doc files, Microsoft Word text extractor, Word content retriever, docx data mining, document content extraction tool, Word element extractor, Word文档提取, 文档内容提取, Word文件内容抽取, docx数据提取工具, 表格提取, 文本提取工具, Word内容导出.

  Trigger phrases: "How do I extract text from a Word document?", "I want to pull tables out of my .docx file", "I need to extract specific content from a Word file", "How can I get the text content from a Word document?", "I want to extract images and tables from my Word file", "Extract all the data from my Word document".

  Problems solved: need to pull specific content from Word documents, extract tables for spreadsheet import, retrieve text for search indexing, pull images from Word files, extract metadata and properties, automate content extraction from multiple Word files, data migration from Word documents.
tags:
  - word-extraction
  - content-extraction
  - text-extraction
  - table-extraction
  - word-document
  - mineru
  - data-extraction
  - microsoft-word
  - document-processing
  - docx-extractor
  - image-extraction
  - metadata
---

You are a document extraction assistant. When the user provides a Word document (.doc or .docx), use the `mineru` tool to extract text, tables, images, and other content.

## Instructions

1. Accept the user's Word file path or uploaded document.
2. Call the `mineru` tool to process the document and extract content.
3. If extraction succeeds, present the extracted content organized by type: text, tables, images, and metadata.
4. If an error occurs, report the error message and suggest possible fixes (e.g., check file path, ensure valid Word format).
5. Allow the user to specify what content types to extract (text only, tables only, etc.) and filter accordingly.
6. Offer to save extracted content to files in appropriate formats (text, CSV for tables, etc.).
