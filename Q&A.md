* Why I see notification, but after click it, the detail activity is blank?

  Please check your log Path set by `getLogPath()`, it's most probably due to BlockCanary cannot write file to that directory.