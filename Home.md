# 😱 Testophobia

Taking the fear out of web application snapshot testing

## Overview

Testophobia runs your web site/application in a headless web browser<sup>\*</sup> and performs the UI actions that you
specify, taking screenshots of the page along the way.  It will compare these snapshots to previously taken versions
(that are known to be correct), and validate that the page still looks and behaves as it should.

<sup>\* Only Google Chrome currently</sup>

## Install

```bash
$ yarn global add testophobia
```

or

```bash
$ npm i -g testophobia
```

## Running Testophobia

Once installed, you'll be able to run the __testophobia__ command.  If the command is not working, the npm/yarn __bin__
directory is probably missing from your PATH. If you did not install Testophobia globally, you'll want to prepend the
__npx__ command when invoking __testophobia__.

## Next Steps 

View the [[Tutorial|tutorial]]

See all [[Configuration Options|configurations]]
