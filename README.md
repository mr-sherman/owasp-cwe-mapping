# CWE to OWASP Top Ten Category Mapping

I found myself writing reporting for CWEs found in Static Application Security Testing (SAST) scans.  The SAST tools that existed were good at generating PDF reports that categorized findings into the OWASP Top ten categories, but weren't very good at including the categories in their REST APIs or other exported formats.  If you are writing reports in Python, this may be helpful to you if you have to present the findings categoriezed in the various OWASP Top Ten Categories.

## Supported Categories

You can classify CWEs for:
 - OWASP Top Ten 2025
 - OWASP Top Ten 2021
 - OWASP Top Ten 2017
 - OWASP Top Ten 2013

## Usage

The file is a series of python dictionaries (maps).  Each CWE - formatted as "CWE-<number>" - maps to an OWASP-style category identifier for the given Top Ten category.
Each OWASP top ten category is a different dictionary, and each key is a CWE that maps to its corresponding number in the top ten.  

A separate dictionary, OWASP_TOP_TEN_NAMES, is provided to look up a classification's full-name, i.e. "Broken Access Control". 

## Future Work 

SANS Top 25
Different languages - JavaScript, R

