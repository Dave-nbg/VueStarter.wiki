Het begint met een interface zoals: 
```
//src/interfaces/IPlaylist.ts
export interface IPlaylist {
    getSongs(): string[];

  }
```
Daarna volgen de Playlists:
```
//src/playlists/Popplaylist

import {injectable} from "inversify";
import { IPlaylist } from "../interfaces/IPlaylist";

@injectable()
export class PopPlayList implements IPlaylist {
    getSongs(): string[] {
        return ["dua lipa ~ a song i like", "Lil kleine ~ succesvol"]
    }
}
```
```
//src/playlists/Rockplaylist
import {injectable} from "inversify";
import { IPlaylist } from "../interfaces/IPlaylist";

@injectable()
export class RockPlayList implements IPlaylist {
    getSongs(): string[] {
        return ["ACDC ~ Highway to hell"]
    }
}
```

Dan volgt de MusicPlayer:
````
//src/MusicPlayer.ts
// MusicPlayer.ts
import { inject, injectable } from "inversify";
import { IPlaylist } from "./interfaces/IPlaylist";

@injectable()
export class MusicPlayer {
  private musicPlayer: IPlaylist;

  constructor(@inject("IPlaylist") playList: IPlaylist) {
    this.musicPlayer = playList;
  }

  play(): void {
    console.log("Afspelen van nummers:");
    this.musicPlayer.getSongs().forEach((song, index) => {
      console.log(`${index + 1}. ${song}`);
    });
  }
}
```

Dan volgt de inversify config:
```
//src/inversify.config.ts
import { Container } from "inversify";
import { IPlaylist } from "./interfaces/IPlaylist";
import { PopPlayList } from "./playlists/PopPlaylist";
import { RockPlayList } from "./playlists/RockPlaylist";
import { MusicPlayer } from "./MusicPlayer";

const container = new Container();

container.bind<MusicPlayer>("MusicPlayer").to(MusicPlayer);


container.bind<IPlaylist>("IPlaylist").to(PopPlayList);

// container.bind<IPlaylist>("IPlaylist").to(RockPlayList);

export {container}
```

Dan volgt de Main om alles uit te voeren:
```
//src/main.ts
import "reflect-metadata";
import { container } from "./inversify.config";
import { MusicPlayer } from "./MusicPlayer";


const console = container.get<MusicPlayer>("MusicPlayer");

console.play();

```
