# SELinux Container Label Guide

| Flag | Context | Use Case |
| --- | --- | --- |
| :Z | Private container_file_t | Single-container volume |
| :z | Shared container_file_t | Multi-container volume |
