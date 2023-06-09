## Overview
A small project where users can combine H2 and O2 molecules to create H2O molecules. They can then merge the H2O molecule with some electricity to perform electrolysis and separate the H2O molecule back to H2 and O2.

The project uses BabylonJS framework for creating WebXR components.  
![](https://github.com/DerwinYan/Portfolio/blob/main/chemLab/chemLab.png)

## Typescript src code
As this project is very small. All logic was in a single file while objects and assets were separated into different file components. Below contains a snippet of the main logic file
```ts
import { Color3, CubeTexture, Engine, MeshBuilder, Scene, SceneLoader, StandardMaterial, Texture, VideoDome, Sound, Mesh, Vector3, Tools, ParticleSystem, Color4, Ray, RayHelper } from "babylonjs"
import 'babylonjs-loaders'
import { GameObject, MeshComponent, TextComponent } from './components/commonComponents'

export class App {
  private engine: Engine;
  private canvas: HTMLCanvasElement;

  /**
  * Creates a scene with basic camera controls.
  * @return { Promise<Scene> } return a scene 
  */
  private async CreateScene(): Promise<Scene> 
  {
    var isFirstFrame = true;
    var isFirstBond = false;
    var isFirstBreak = false;
    const scene = new Scene(this.engine);
    scene.createDefaultCameraOrLight(true, true, true);  

    //Camera GO
    var camera = scene.activeCamera;
    

    //Create H2O gameobject
    const h2o = new MeshComponent();
    await h2o.ImportAsync(scene, 'H2O.glb');
    //Add h2o label
    const h2oLabel = new TextComponent(scene, 'h2oLabel', 'H2O');
    h2oLabel.SetPosition(new Vector3(0,-0.75,0));
    const h2oGO = new GameObject('h2o GO', scene);
    h2oGO.AddAbstractMeshChild(h2o.root);
    h2oGO.AddMeshChild(h2oLabel.mesh);
    h2oGO.SetPosition(new Vector3(-2,100,8));

    //Create 2H2 gameobject
    const h2_1 = new MeshComponent();
    await h2_1.ImportAsync(scene, 'H2.glb');
    const h2_2 = new MeshComponent();
    await h2_2.ImportAsync(scene, 'H2.glb');
    h2_1.SetPosition(new Vector3(0,0.25,0));
    h2_2.SetPosition(new Vector3(0,0,0));
    h2_1.AddChild(h2_2);
    const h2Label = new TextComponent(scene, 'h2Label', '2 H2');
    h2Label.SetPosition(new Vector3(0,-0.75,0));
    const meshParent = new GameObject('H2 parent', scene);
    meshParent.AddAbstractMeshChild(h2_1.root);
    meshParent.AddAbstractMeshChild(h2_2.root);
    const h2GO = new GameObject('2H2 GO', scene);
    h2GO.AddTransformChild(meshParent.root);
    h2GO.AddMeshChild(h2Label.mesh);
    h2GO.SetPosition(new Vector3(-2,0,8));
    h2GO.AddDragBehaviour();

    //Create o2 gameobject
    const o2 = new MeshComponent();
    await o2.ImportAsync(scene, 'O2.glb');
    //Add o2 label
    const o2Label = new TextComponent(scene, 'o2Label', 'O2');
    o2Label.SetPosition(new Vector3(0,-0.75,0));
    const o2GO = new GameObject('O2 GO', scene);
    o2GO.AddMeshChild(o2Label.mesh);
    o2GO.AddAbstractMeshChild(o2.root);
    o2GO.SetPosition(new Vector3(2,0,8));
    o2GO.AddDragBehaviour();

    //Create electricity gameobject
    const bolt = new MeshComponent();
    await bolt.ImportAsync(scene, 'electricity.glb');
    //Add electrivity label
    const electricityLabel = new TextComponent(scene, 'electricityLabel', 'Electricity');
    electricityLabel.SetPosition(new Vector3(0,-0.75,0));
    const boltGO = new GameObject('bolt GO', scene);
    boltGO.AddMeshChild(electricityLabel.mesh);
    boltGO.AddAbstractMeshChild(bolt.root);
    boltGO.SetPosition(new Vector3(0,-200,8));

    //=============================
    // Narration
    //=============================
    const welcomeTxt = new TextComponent(scene, 'welcomeTxt', 
    'Welcome to our chemistry class! Try creating water (H2O) by combining 2 hydrogen (2 H2) and 1 oxygen (O2).', 10, 20);
    welcomeTxt.SetPosition(new Vector3(0,1.5,8));

    const electrolysisTxt = new TextComponent(scene, 'electrolysisTxt', 
    'Great! Now break their bonds apart by running some current. This process is also known as electrolysis.', 10, 20);
    electrolysisTxt.SetPosition(new Vector3(1000,1.5,8));

    const outroTxt = new TextComponent(scene, 'outroTxt', 
    "Nice! Now you're a true chemist! This is the end of the lab, stay tuned for more in the future!", 10, 20);
    outroTxt.SetPosition(new Vector3(1000,1.5,8));

    const waterSFX = this.LoadAudio(scene, 'waterSFX', 'assets/audio/waterSFX.mp3');
    const electricitySFX = this.LoadAudio(scene, 'waterSFX', 'assets/audio/electricitySFX.mp3');
    const awardBGM = this.LoadAudio(scene, 'waterSFX', 'assets/audio/awardBGM.mp3');

    //testing particle system
    const particleSystem = new ParticleSystem('testPart', 1000, scene);
    particleSystem.particleTexture = new Texture('assets/textures/flare.png');
    particleSystem.emitter = new Vector3(0,0,0);
    particleSystem.minEmitBox = Vector3.Zero();
    particleSystem.maxEmitBox = Vector3.Zero();
    particleSystem.color1 = new Color4(1,1,1,1);
    particleSystem.blendMode = ParticleSystem.BLENDMODE_ONEONE;
    particleSystem.minSize = 0.25;
    particleSystem.maxSize = 0.25;
    particleSystem.minLifeTime = 1.0;
    particleSystem.maxLifeTime = 1.0;
    particleSystem.emitRate = 50;
    //particleSystem.start();
    //=============================
    // Adding collision behaviours
    //=============================
    scene.registerBeforeRender(function()
    {
      if (!isFirstFrame)
      {
        //2H2 + O2 intersect behaviour
        if (h2_1.root.intersectsMesh(o2.root, false, true) || h2_2.root.intersectsMesh(o2.root, false, true))
        {
          //Bring water to position
          h2oGO.root.setAbsolutePosition(o2GO.root.position);
          boltGO.root.setAbsolutePosition(o2GO.root.position.add(new Vector3(-4,0,0)));
          h2GO.RemoveDragBehaviour();
          o2GO.RemoveDragBehaviour();

          h2oGO.AddDragBehaviour();
          boltGO.AddDragBehaviour();

          h2GO.root.position.y = 100;
          o2GO.root.position.y = 200;

          if (!isFirstBond)
          {
            welcomeTxt.SetPosition(new Vector3(1000,1.5,8));
            electrolysisTxt.SetPosition(new Vector3(0,1.5,8));

            isFirstBond = true;
          }

          //Play minecraft brewing stand sound
          waterSFX.play();
        }

        //H2O + bolt intersect behaviour
        if (h2o.root.intersectsMesh(bolt.root, false, true))
        {
          //Bring back 2H2 and O2 to position with offset in x axis to prevent collision
          h2GO.root.setAbsolutePosition(h2oGO.root.position.subtract(new Vector3(4,0,0)));
          o2GO.root.setAbsolutePosition(h2GO.root.position.add(new Vector3(4,0,0)));
          h2oGO.RemoveDragBehaviour();
          boltGO.RemoveDragBehaviour();

          h2GO.AddDragBehaviour();
          o2GO.AddDragBehaviour();

          h2oGO.root.position.y = 100;
          boltGO.root.position.y = 200;

          if (!isFirstBreak)
          {
            electrolysisTxt.SetPosition(new Vector3(1000,1.5,8));
            outroTxt.SetPosition(new Vector3(0,1.5,8));

            isFirstBreak = true;

            //Play channel 8 star award song (short ver)
            awardBGM.play();
          }
          
          //Play some electricity sound
          electricitySFX.play();

        }

        //Show particles if 2h2 + o2 near each other
        if (h2GO.root.position.subtract(o2GO.root.position).length() <= 3)
        {
          const direction = o2GO.root.position.subtract(h2GO.root.position);
          particleSystem.emitter = h2GO.root.position;
          particleSystem.direction1 = particleSystem.direction2 = direction;
          const dist = h2GO.root.position.subtract(o2GO.root.position).length() / 2;
          particleSystem.minLifeTime = particleSystem.maxLifeTime = dist;
          particleSystem.start();
        }

        //Show particles if h2o + bolt near each other
        else if (h2oGO.root.position.subtract(boltGO.root.position).length() <= 3)
        {
          const direction = boltGO.root.position.subtract(h2oGO.root.position);
          particleSystem.emitter = h2oGO.root.position;
          particleSystem.direction1 = particleSystem.direction2 = direction;
          const dist = h2oGO.root.position.subtract(boltGO.root.position).length() / 2;
          particleSystem.minLifeTime = particleSystem.maxLifeTime = dist;
          particleSystem.start();
        }
        else
        {
          particleSystem.stop();
        }
      }

      else
        isFirstFrame = false;

      //Raycast to rotate object
      const rayLength = 50;
      var rayOrigin = camera.position;
      var localFwdVec = Vector3.TransformCoordinates(new Vector3(0,0,1), camera.getWorldMatrix());
      var direction = Vector3.Normalize(localFwdVec.subtract(rayOrigin));
      var ray = new Ray(rayOrigin, direction, rayLength);
      var hit = scene.pickWithRay(ray);
      if (hit.pickedMesh)
      {
        console.log(hit.pickedMesh.name);
        if (hit.pickedMesh.name == 'h2')
          meshParent.root.rotate(new Vector3(0,1,0), 0.05);

        else if (hit.pickedMesh.name == 'o2')
          o2.root.rotate(new Vector3(0,1,0), 0.05);

        else if (hit.pickedMesh.name == 'h2o_primitive1' || hit.pickedMesh.name == 'h2o_primitive0')
          h2o.root.rotate(new Vector3(0,1,0), 0.05);

        //Rotate bolt
        else if (hit.pickedMesh.name == 'pPlane1_phong1_0' || hit.pickedMesh.name == 'pPlane1_Material_0_0')
          bolt.root.rotate(new Vector3(0,1,0), 0.05);
      }


    });

    //Create skybox
    this.CreateSkybox(scene);
    //scene.debugLayer.show();

    const xr = await scene.createDefaultXRExperienceAsync({
      uiOptions: {
        sessionMode: 'immersive-vr'
      }
    });
    return scene;
  }

  /**
  * Load audio file and return Sound asset
  * @param scene babylonjs scene
  * @param name audio name
  * @param filePath path of audio asset
  */
  CreateSkybox(scene: Scene)
  {
    const skybox = MeshBuilder.CreateBox("skybox", { size: 1000 }, scene);
    const skyboxMat = new StandardMaterial("skyboxMat");

    skyboxMat.backFaceCulling = false;
    skyboxMat.reflectionTexture = new CubeTexture('assets/textures/skybox', scene);
    skyboxMat.reflectionTexture.coordinatesMode = Texture.SKYBOX_MODE;
    skyboxMat.diffuseColor = new Color3(0,0,0);
    skyboxMat.specularColor = new Color3(0,0,0);
    skybox.material = skyboxMat;
  }

  /**
  * Creates a canvas with a specified html element and runs the scene
  * @param canvasID element ID to create canvas on
  * @param authoringData dict of dicts with string as key and value. Not in use atm
  */
  CreateXRScene(canvasID: string, authoringData: { [dataType: string]: { [key: string]: any } }) 
  {
    this.canvas = document.getElementById(canvasID) as HTMLCanvasElement;
    this.engine = new Engine(this.canvas, true);
    const scene = this.CreateScene();
    scene.then(scene => {
      this.engine.runRenderLoop(() => {
        scene.render();
      });
    })
  }

  /**
  * Resize window 
  */
  Resize()
  {
    this.engine.resize();
  }

  /**
  * Load audio file and return Sound asset
  * @param scene babylonjs scene
  * @param name audio name
  * @param filePath path of audio asset
  */
  LoadAudio(scene: Scene, name: string, filePath: string): Sound
  {
    const audio = new Sound(name, filePath, scene);
    audio.setVolume(0.35);
    return audio;
  }
}
```