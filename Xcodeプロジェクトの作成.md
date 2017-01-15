# Xcodeのインストール
MacBookでApp Storeを起動し、Xcodeをインストールします:<br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/search_xcode.png?raw=true" width="640" /><br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/install_xcode.png?raw=true" width="640" />

# Xcodeプロジェクトの作成
1. インストールしたXcodeを起動します。
2. 以下の流れに従って、Xcodeプロジェクトを作成します:<br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/create_a_new_project.png?raw=true" width="640" /><br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/select_the_game_template.png?raw=true" width="800" /><br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/new_project_option.png?raw=true" width="800" /><br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/done_creating_project.png?raw=true" width="800" /><br/>
3.以上で、プロジェクトが作成されます。

# Xcodeプロジェクトのクリーンアップ
1. Xcode SpriteKitプロジェクトに最初から書かれているプログラムを削除します:<br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/delet_sks_file.png?raw=true" width="800" /><br/>
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/clean_gameviewcontroller.png?raw=true" width="800" /><br/>
**[修正後の`GameViewController.swift`]**<br/>
``` swift
//
//  GameViewController.swift
//  ShootingGame
//
//  Created by Hidenori Kojima on 2017/01/15.
//  Copyright © 2017年 Hidenori Kojima. All rights reserved.
//

import UIKit
import SpriteKit
import GameplayKit

class GameViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        
        if let view = self.view as! SKView? {
            let scene = GameScene(size: view.frame.size)
            // Set the scale mode to scale to fit the window
            scene.scaleMode = .aspectFill
            
            // Present the scene
            view.presentScene(scene)

            view.ignoresSiblingOrder = true
            
            view.showsFPS = true
            view.showsNodeCount = true
        }
    }

    override var shouldAutorotate: Bool {
        return true
    }

    override var supportedInterfaceOrientations: UIInterfaceOrientationMask {
        if UIDevice.current.userInterfaceIdiom == .phone {
            return .allButUpsideDown
        } else {
            return .all
        }
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Release any cached data, images, etc that aren't in use.
    }

    override var prefersStatusBarHidden: Bool {
        return true
    }
}
```
<img src="https://github.com/kojima/simple-spritekit-shooting/blob/master/screenshots/wiki/clean_gamescene.png?raw=true" width="800" /><br/>
**[修正後の`GameScene.swift`]**<br/>
``` swift
//
//  GameScene.swift
//  ShootingGame
//
//  Created by Hidenori Kojima on 2017/01/15.
//  Copyright © 2017年 Hidenori Kojima. All rights reserved.
//

import SpriteKit
import GameplayKit

class GameScene: SKScene {
    
    override func didMove(to view: SKView) {
    }
    
    
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
    }
    
    override func update(_ currentTime: TimeInterval) {
        // Called before each frame is rendered
    }
}
```
以上でクリーンアップ完了です

# シューティングゲーム作成開始！
<a href="https://github.com/kojima/simple-spritekit-shooting/tree/step01">step01のプログラム</a>と、上でクリーンアップしたプログラムの違いを見比べながら、プログラムを付け足していき、順番にゲームを作っていきましょう！