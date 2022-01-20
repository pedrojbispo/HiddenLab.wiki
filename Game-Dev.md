# FPS MicroGame

Na realização do projecto FPS microgame, foi desenlvolvido map design, usando um plugin chamado ProBuilder, que me permitei modelar map como fosse feito software de modulação 3D, tipo Blender.

Todos conceitos do Kart microgame for usados, em termos de menu existe um level selector, tambem, foi implementado reset do nivel apos derrota, em que basta so replicar a LoseScene para os 3 niveis, a WinScene tambem é replicada mas transita para o proximo nivel.

### Como usar o Probuilder

Se o probuilder não estiver ativo, tem se de ir ao package manager do unity e ativar. 
[img]

Apos a ativação vai se a Tools > Probuilder > Probuilder Window, para ter acesso aos comandos.

Com o probuilder é possivel criar cubos, planos, esferas, cilindros, cones, escadas, arcos e outro mais, e sao ajustaveis na sua criação, antes de criar um shape aparece o shape em preview com um painel de criação. 
O Probuilder oferece tools semelhantes ao blender, top-center da viewport é possivel mudar o modo de manipulação, que sao objecto, vertices, beiras(edges) e faces.

### Manipulação do Microgame para o projecto final

No projecto final eu usei a asset store para adquir models, musica e mecanicas

Links:
https://assetstore.unity.com/packages/audio/music/electronic/dark-future-music-3777
https://assetstore.unity.com/packages/templates/systems/key-door-system-fps-microgame-approved-add-ons-175210
https://youtu.be/rMWiPUCIQpA (Key Tutorial)
https://assetstore.unity.com/packages/tools/particles-effects/led-light-blocks-195651
https://assetstore.unity.com/packages/3d/props/interior/modern-table-with-chairs-83834
https://assetstore.unity.com/packages/3d/props/interior/old-military-bed-40205
https://assetstore.unity.com/packages/3d/props/sci-fi-crate-70278
https://assetstore.unity.com/packages/3d/props/guns/shotgun-26685
https://assetstore.unity.com/packages/3d/props/weapons/weapon-master-scifi-weapon-1-lite-134423
https://assetstore.unity.com/publishers/4986 (Free textures Packs)

Manipular os prefebs o microgame é facil, basta duplicar o prebab, abrir o prebab clone feito, e colocar e ajustar o asset novo no local do prefeito, e esconder ou remover ou asset anterior. 

O asset das keys é certificado que funciona plug-in-play com o FPS microgame, mas existe um erro com uma script(keydoor_systemplayer.cs) que tive que arranjar antes de consequir usar.
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class KeyDoorSystem_Player : MonoBehaviour
{

    [SerializeField] private Camera playerCamera;
    private CharacterController characterController;
    private float cameraVerticalAngle;

    private void Awake() 
    {
        characterController = GetComponent<CharacterController>();
        Cursor.visible = false;
    }

    private void Update() 
    {
        Vector3 moveVector = new Vector3(Input.GetAxisRaw(GameConstants.k_AxisNameHorizontal), 0f, Input.GetAxisRaw(GameConstants.k_AxisNameVertical));

        // Constrain move input to a maximum magnitude of 1, otherwise diagonal movement might exceed the max move speed defined
        moveVector = Vector3.ClampMagnitude(moveVector, 1);
        moveVector = transform.TransformVector(moveVector);

        float moveSpeed = 10f;
        characterController.Move(moveVector * moveSpeed * Time.deltaTime);



        float rotationSpeed = 1f;
        // Horizontal character rotation
        {
            // Rotate the transform with the input speed around its local Y axis
            transform.Rotate(new Vector3(0f, (Input.GetAxisRaw("Mouse X") * rotationSpeed), 0f), Space.Self);
        }

        // Vertical camera rotation
        {
            // Add vertical inputs to the camera's vertical angle
            cameraVerticalAngle += Input.GetAxisRaw("Mouse Y") * rotationSpeed;

            // Limit the camera's vertical angle to min/max
            cameraVerticalAngle = Mathf.Clamp(cameraVerticalAngle, -89f, 89f);

            // Apply the vertical angle as a local rotation to the camera transform along its right axis (makes it pivot up and down)
            playerCamera.transform.localEulerAngles = new Vector3(cameraVerticalAngle, 0, 0);
        }
    }


    public class GameConstants
    {
        // all the constant string used across the game
        public const string k_AxisNameVertical = "Vertical";
        public const string k_AxisNameHorizontal = "Horizontal";
        public const string k_MouseAxisNameVertical = "Mouse Y";
        public const string k_MouseAxisNameHorizontal = "Mouse X";
        public const string k_AxisNameJoystickLookVertical = "Look Y";
        public const string k_AxisNameJoystickLookHorizontal = "Look X";
        
        public const string k_ButtonNameAim = "Aim";
        public const string k_ButtonNameFire = "Fire";
        public const string k_ButtonNameSprint = "Sprint";
        public const string k_ButtonNameJump = "Jump";
        public const string k_ButtonNameCrouch = "Crouch";

        public const string k_ButtonNameGamepadFire = "Gamepad Fire";
        public const string k_ButtonNameGamepadAim = "Gamepad Aim";
        public const string k_ButtonNameSwitchWeapon = "Mouse ScrollWheel";
        public const string k_ButtonNameGamepadSwitchWeapon = "Gamepad Switch";
        public const string k_ButtonNameNextWeapon = "NextWeapon";
        public const string k_ButtonNamePauseMenu = "Pause Menu";
        public const string k_ButtonNameSubmit = "Submit";
        public const string k_ButtonNameCancel = "Cancel";
        public const string k_ButtonReload = "Reload";
    }
}
```