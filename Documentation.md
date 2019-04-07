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