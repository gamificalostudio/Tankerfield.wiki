# Documentation : Guide

How to code for the Tankerfield project.

# Object class

## Creating objects

When you create an object you must create a / some static textures and animations.

Example:

```.cpp
//Obj_TeslaTrooper.h
static SDL_Texture* tex;
static Animation* walk;

//Obj_TeslaTrooper.cpp
bool Obj_TeslaTrooper::Start()
{
	pugi::xml_node tesla_trooper_node = app->config.child("object").child("tesla_trooper");

	if (tex == nullptr)
	{
		tex = app->tex->Load("textures/Objects/shk-sheet.png");
	}
	curr_tex = tex;
  
	if (walk == nullptr)
	{
		walk = new Animation;
		walk->LoadAnimation(tesla_trooper_node.child("animations").child("walk"));
	}
	curr_anim = walk;

	return true;
}
```

And point `SDL_Texture * curr_tex` to the texture you want to draw from.
And point `Animation * curr_anim` to the animation you want to draw.

You won't need to override the PostUpdate, it will use the values you've provided.

```.cpp
bool Object::PostUpdate(float dt, Camera * camera)
{
	fPoint screen_pos = app->map->MapToScreenF(pos_map);

	app->render->Blit(
		curr_tex,
		screen_pos.x - draw_offset.x,
		screen_pos.y - draw_offset.y,
		camera,
		&curr_anim->GetFrame(angle));

	return true;
}
```

You can also specify the `iPoint draw_offset` to change where the texture is drawn.

**IMPORTANT: `Animation * curr_anim` is involved in sprite sorting and camera culling processes. If you don't set it, the object will not be drawn.**

# Weapons

To create a new weapon you must:

1. Define its properties in the xml

```.xml
//config.xml

<weapons>
    <basic>
      <bullet_damage value ="50"/>
      <bullet_speed value ="10"/>
      <bullet_life_ms value ="2000"/>
      <time_between_bullets value ="500"/>
    </basic>
  </weapons>
```

2. Create a new case in `enum class WEAPON`

```.cpp
//Obj_Tank.h

enum class WEAPON
{
	BASIC,
	MAX
};
```

3. Load the properties

```.cpp
//Obj_Tank.cpp

bool Obj_Tank::Start()
{
	if (weapons_info == nullptr)
	{
		pugi::xml_node weapons_node = app->config.child("weapons");
		weapons_info = new WeaponInfo[(uint)WEAPON::MAX];
		weapons_info[(uint)WEAPON::BASIC].LoadProperties(weapons_node.child("basic"));
		weapons_info[(uint)WEAPON::FLAMETHROWER].LoadProperties(weapons_node.child("flamethrower"));
	}
	return true;
}
```

4. Define the shoot effect of the weapon in a new function called Shoot"NameOfTheWeapon"() inside Obj_Tank

```
//Obj_Tank.cpp

void Obj_Tank::ShootBasic()
{
	Obj_Bullet * bullet = (Obj_Bullet*)app->objectmanager->CreateObject(ObjectType::BASIC_BULLET, turr_pos + shot_dir * cannon_length);
	bullet->SetBulletProperties(
		weapons_info[(uint)basic_shot].bullet_speed,
		weapons_info[(uint)basic_shot].bullet_life_ms,
		weapons_info[(uint)basic_shot].bullet_damage,
		shot_dir,
		turr_angle);
}
```

5. Fill the corresponding position in the functions pointer array

```.cpp
//Obj_Tank.cpp

bool Obj_Tank::Start()
{
	shot_function[(uint)WEAPON::BASIC] = &Obj_Tank::ShootBasic;
	return true;
}
```