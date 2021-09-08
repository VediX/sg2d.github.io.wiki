## constructor(config)

Создаёт экземпляр сцены

	 * @param {object} config
	 * @param {undefined|string}	[config.canvasId=void 0] По умолчанию ищется первый CANVAS
	 * @param {number}			[config.cellsizepix=32]
	 * @param {object}			[config.camera=void 0] - Config or instanceof SG2DCamera
	 * @param {boolean}			[config.camera.rotation=true]
	 * @param {number}				[config.camera.rotate=0]
	 * @param {object}				[config.camera.position={x: 0, y: 0}]
	 * @param {number}				[config.camera.scale_min=1]
	 * @param {number}				[config.camera.scale_max=16]
	 * @param {flag}				[config.camera.movement_by_pointer=0]
	 * @param {number}				[config.camera.rotate_adjustment=0
	 * @param {object}			[config.clusters=void 0] - Config or instanceof SG2DClusters
	 * @param {number}				[config.clusters.areasize=128]
	 * @param {object}			[config.pointer=void 0] - Config or instanceof SG2DPointer
	 * @param {function}		[config.iterate=void 0]
	 * @param {function}		[config.resize=void 0]
	 * @param {object}			[config.layers={main: {}}]
	 * @param {object}			[config.pixi] - Config for PIXI.Application constructor
	 * @param {HTMLElement}		[config.pixi.resizeTo=canvas.parentElement]
	 * @param {number}				[config.pixi.backgroundColor=0x000000]
	 * @param {boolean}			[config.pixi.antialias=false]
	 * @param {boolean}			[config.pixi.autoStart=true]
	 * @param {number}				[config.pixi.width=100]
	 * @param {number}				[config.pixi.height=100]
	 * @param {object}	[config.matter=void 0] - Config for Matter.Engine constructor. For MatterJS to connect, you need to transfer at least an empty object or true value!
	 * @param {object}		[config.matter.gravity=void 0] - Example for setting gravity
	 * @param {array}	[config.plugins=void 0] - Array of string, example: ["sg2d-transitions", ...]
	 * @param {object|string}	[config.sound=void 0] - Sound config file path or sound settings
	 * @param {object}				[config.sound.options={}]
	 * @param {object|string}			[config.sound.options.config=void 0] - File path to sound config or object sound config
	 * @param {undefined|string}			[config.sound.options.music_dir=void 0] - Music directory
	 * @param {undefined|string}			[config.sound.options.sounds_dir=void 0] - Sounds directory
	 * @param {undefined|string}			[config.sound.options.library_pathfile=void 0] - Path to the PIXI.Sound library file is applied only the first time the parameter is passed
	 * @param {object}				[config.sound.properties={}]
	 * @param {boolean}				[config.sound.properties.sounds=true]
	 * @param {boolean}				[config.sound.properties.music=true]
	 * @param {number}					[config.sound.properties.musicVolume=100]
	 * @param {number}					[config.sound.properties.soundsVolume=100]
	 * @param {boolean}				[config.sound.properties.muteOnLossFocus=true]
	 * @param {number}					[config.sound.properties.volumeDecreaseDistance=0]
	 * @param {boolean}				[config.sound.properties.environment2D=true]
	 * @param {boolean}				[config.sound.properties.bass=false]
	 * @param {undefined|string}			[config.sound.properties.view=void 0]
	 * @param {object}			[config.deferred=SG2D.Deferred()] - Promise that will be executed when the scene is created and run

