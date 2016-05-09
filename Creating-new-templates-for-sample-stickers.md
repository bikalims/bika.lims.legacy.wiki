Adding custom templates for sample stickers is quite simple.

1. In your instance (zeocluster or zinstance) create a 'stickers' folder.
2. In your buildout.cfg, add the following to all [client*] or [instance] sections:

```
zcml-additional = 
    <configure
     xmlns="http://namespaces.zope.org/zope"
     xmlns:plone="http://namespaces.plone.org/plone">
         <plone:static
          directory="${buildout:directory}/stickers"
          type="stickers"
          name="custom-stickers"
         />
    </configure>
```

3. run `bin/buildout`

Then you can create any number of *.pt files inside the stickers/ folder.  Generating correct sticker layout is just a matter of correct HTML and CSS. There are some examples in bika.lims [here](https://github.com/bikalabs/bika.lims/tree/master/bika/lims/browser/templates/stickers), and a really simple one [here](https://gist.github.com/rockfruit/de832b60d7706fbcc723742586d78646) which prints side-by-side stickers.
