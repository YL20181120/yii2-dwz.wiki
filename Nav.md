1. 树形菜单
`php
return [
	[
		'label'=>'系统管理',
		'menus' => [
			[
				'label' => '用户管理',
				'url'	=> ['user/index'],
			],
			[
				'label' => 'T1',
				'visible'=>true,
				'menus'	=> [
					[
						'label' => '控件测试',
						//'url'	=> ['user/t']
						'menus' => [
							[
								'label' => '深度测试',
								'url'	=> ['user/t']
							],
						]
					],
				]
			]
		],
	],
	[
		'label'=>'系统管理1',
		'menus' => [
			[
				'label' => '用户管理1',
				'url'	=> ['user/index'],
			],
			[
				'label' => 'T11',
				'url'	=> ['user/index'],
				'visible'=>true
			]
		],
	],
];`