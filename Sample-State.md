Sample State in OverworldMap.js

`window.OverworldMaps = {`
  `Home: {`
    `lowerSrc: "./dist/images/maps/Homelower.png",`
    `upperSrc: "./dist/images/maps/HomeUpper.png",`
    `gameObjects: {`
        `mainCharacter: new Person{`
            `isPlayerControlled: true,`
            `x: 0,`
            `y: 0,`
            `src: "./dist/images/person/mainCharacter.png",`
            `talking: [{`
                 `events:[`
                 `{type: "", text: ""},`
                 `]`
            `}]`
        `},`
        `shopA: new Shop{`
            `x: 0,`
            `y: 0,`
            `src: "./dist/images/shop/shopA.png",`
            `objectSizeX: 48,`
            `objectSizeY: 32,`
        `},`
    `},`
    `walls: {`
        `[utils.asGridCoord(0, 1)]: true,`
    `},`
    `cutsceneSpaces: {`
        `[utils.asGridCoord(5, 10)]: [`
            `{`
                `events: [`
                    `{ type: "changeMap", map: "Street" }`
                `]`
            `}`
        `],`
    `},`
  `}`
`}`