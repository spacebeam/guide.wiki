<!-- WIKIDOC CONFIG
--filename documentation.pdf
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
<div class='covertitle'>The <b>Computer</b> Nonsense Guide<br><span class='generated'>Or the influence of chaos on reason! ###_WIKIDOC_GENDATE_###</span></div>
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

The Computer Nonsense Guide describe both the languages and the operating system of Nonsense Worlds, Inc. Artificial Intelligence Laboratory completely documented by this guide.

The software environment and operating-system-like parts contain many things which are still in a state of flux. This work confines itself primarily to the stabler parts of the system, and does not address the window system, user interface and application programming interface at all.

The Computer Nonsense Guide is product of the efforts of many people too numerous to list here and of the unique environment of the Nonsense Worlds, Inc. Artificial Intelligence Laboratory.

[Nonsense](https://nonsense.ws) runs an open-source multidisciplinary research laboratory that conducts open work on distributed systems, tropical monkeys, artificial intelligence and high-performance computing.

Our primary base is within the High Performance Computing community. However, after the fact that mostly every mobile device is a supercomputer these days our users come from a wide variety of industries.

**Our Mission**: Driven by [nonsense](https://nonsense.ws) we focus on multi-dimensional research providing tools inside a simple tiling window environment for play, work and science.

**Our Goal**: Provide a distributed AI toolkit and workspace environment for machines of all ages.

We build on top of [Debian](https://www.debian.org/) plus all Computer [Nonsense](https://nonsense.ws) tools like additional semi-autonomous assistant, custom [tiling window](https://i3wm.org/docs/) interface and heavy focus on Lisp, Lua, Erlang and Python.

Other native [ZMTP](http://zmtp.org/) implementations are libzmq (C++), NetMQ (C#), JeroMQ (Java), libzmtp (C).

You can easily talk to any other ZeroMQ socket or a more standard MPI stack on your network. 

This integration enables millions of machines to communicate with [Torch](http://torch.ch), [PyTorch](http://pytorch.org/), [OpenResty](http://openresty.org/), [LÖVE](https://love2d.org), [Tornado](http://www.tornadoweb.org/en/stable/), [Turbo](https://turbo.readthedocs.io/en/latest/) or your favorite [Singularity](http://singularity.lbl.gov) instance and focus around mutualism and balance inside distributed systems of [C](https://en.wikipedia.org/wiki/C_(programming_language)), [Python](http://python.org), [Lua](https://lua.org) and [BEAM](http://erlang.org) processes.

We make a stable workspace that anyone can use today, at [nonsense](https://nonsense.ws) these things work together into one unified environment with native support for [Luerl](https://luerl.org) and [LFE](http://lfe.io).

> My aim is: to teach you to pass from a piece of disguised nonsense to something that is patent nonsense.
> - Ludwig Wittgenstein