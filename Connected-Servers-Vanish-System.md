Here is how to setup your vanish that connected to your servers
Mean when staff vanish in for example thepit, they will be get vanished on practice

Goto **config.yml** file. In this file there is a section **settings.vanish.server-sync**
By default its enabled... You just need to setup it's values
There are 2 arguments required


## port
This is a unique port that not be used by other applications & services
Set this port and save it some where

## other-server-ports
In this section you most set other server's unique **port** value...


## Example                                                                                   
**Thepit config.yml**:                                                                                                                                                                       
`server-sync:`                                                                                   
  `  enabled: true`                                                                                   
  `  port: 4512`                                                                                   
  `  other-server-ports:`                                                                                   
    `    - 4612`                                                                                   
    `    - 7154`                                                                                   
**Practice config.yml**:                                                                                                                                                                         
`server-sync:`                                                                                   
  `  enabled: true`                                                                                   
  `  port: 4612`                                                                                   
  `  other-server-ports:`                                                                                   
    `    - 4512`                                                                                   
    `    - 7154`                                                                                       
**SkyWars config.yml**:                                                                                                                                                                         
`server-sync:`                                                                                   
  `  enabled: true`                                                                                   
  `  port: 7154`                                                                                   
  `  other-server-ports:`                                                                                   
    `    - 4512`                                                                                   
    `    - 4612`                                                                                       
