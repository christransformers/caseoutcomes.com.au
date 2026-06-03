---
title: "{{ .Name | humanize | title }}"
jurisdiction: "{{ .Params.jurisdiction | default "unknown" }}"
type: "{{ .Params.type | default "decision" }}"
source: "{{ .Params.source | default "unknown" }}"
date: "{{ .Params.date | default now.Format "2006-01-02" }}"
citation: "{{ .Params.citation | default "" }}"
url: "{{ .Params.url | default "" }}"
draft: false
---
{{ .Content }}
