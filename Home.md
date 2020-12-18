<!-- WIKIDOC CONFIG
--filename guide.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'>The Computer Nonsense Guide<br><span class='generated'>Live for the Swarm! ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of wikidoc config section -->

<!-- WIKIDOC PDFONLY
<h1>Abstract</h1>
WIKIDOC PDFONLY -->
"An object is really a function that has no name and that gets its argument a message and then look at that message and decide what to do next." &mdash; Richard P. Gabriel

This guide is product of the efforts of many people too numerous to list here and the unique environment of our  open-source community.

The document confines itself primarily to the stabler parts of the system, and does not address the window system, user interface or application programming interfaces at all.

Spacebeam offers Luna a custom Debian (x86_64) distribution that enables easily build Linux clusters, grid endpoints and visualization on tiled-displays; installation, consulting and support is also available.

We are a multidisciplinary open-source research & development community that conducts work on distributed systems, artificial intelligence and high-performance computing.

**Our Mission**: provide tools inside a simple workspace for play, work and science!

**Our Goal**: a distributed workspace environment and AI toolkit for machines of all ages.

## Computer Language-games

How many kinds of sentences are there? Say assertion, question and command?, there are countless kinds; countless different kinds of use of all the things we call "signs", "words", "sentences". And this diversity is not something fixed, given once for all; but new types of language, new language-games, as we may say, come into existence, and others become obsolete and get forgotten. We can get a picture of this in mathematics.

The word "language-game" is used here to emphasize the fact that the speaking of language is part of an activity, or of a form of life.

Consider the variety of language-games in the following examples, and in others:

- Giving orders, and acting on them
- Describing an object  by its appearace, or by its measurements
- Constructing an object from a description
- Reporting an event
- Speculating about the event
- Forming and testing a hypothesis
- Presenting the results of an experiment in tables and diagrams
- Making up a story; and reading one
- Acting in a play
- Singing rounds
- Guessing riddles
- Cracking a joke; telling one
- Solving a problem in applied arithmetic
- Translating from one language into another
- Requesting, thanking, cursing, greeting, praying

It is interesting to compare the diversity of the tools of language and the ways they are used, the diversity of kinds of word and sentence, with what logicians have said about the structure of language. This includes the author of the Tractatus Logico-Philosophicus.

## Core ideas
- Let it crash!
- Functions are a form of objects.
- Message passing and function calling are analogous.
- Asynchronous message passing is necessary for non-blocking systems.
- Selective receive allow to ignore messages uninteresting now.

## Getting started
Your system need the latest release of Erlang, LuaJIT (with luarocks) and Singularity installed.

### Installation
Then run this command:

`TBD`

For help, including a list of commands, run:

`$ luna --help`

Congratulations, you are jacked up and good to go!