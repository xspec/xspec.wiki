To add support for XSpec in nXML mode such that nXML mode will use the XSpec schema with XSpec files:

1. `M-x nxml-mode RET` to switch to nXML mode.

1. Select `rng-schema-locating-files` for customization:

   1. Either,

      - using the menu, select **Options** - **Customize Emacs** - **Specific Option**,

      or,

      - using the keyboard, enter `M-x customize-variable RET`

   1. Enter `rng-schema-locating-files RET`

1. Select the one of the **INS** buttons to insert a new **File:** text box.

1. Enter the location of [`editors/emacs/schemas.xml`](https://github.com/xspec/xspec/blob/master/editors/emacs/schemas.xml) as the value for the new **File:** text box.

1. Select the **State** button and select the **Save for Future Sessions** option.

You could also customize `rng-preferred-prefix-alist` to add the XSpec namespace URI, `http://www.jenitennison.com/xslt/xspec`, and preferred prefix, `x`, if you want.
