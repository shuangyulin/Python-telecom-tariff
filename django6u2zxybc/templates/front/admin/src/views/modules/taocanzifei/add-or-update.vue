<template>
	<div class="addEdit-block">
		<el-form
			class="add-update-preview"
			ref="ruleForm"
			:model="ruleForm"
			:rules="rules"
			label-width="180px"
		>
			<template >
				<el-form-item class="input" v-if="type!='info'"  label="名称" prop="mingcheng" >
					<el-input v-model="ruleForm.mingcheng" placeholder="名称" clearable  :readonly="ro.mingcheng"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="名称" prop="mingcheng" >
					<el-input v-model="ruleForm.mingcheng" placeholder="名称" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="档位（按月计费套餐费用）" prop="dangwei" >
					<el-input v-model="ruleForm.dangwei" placeholder="档位（按月计费套餐费用）" clearable  :readonly="ro.dangwei"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="档位（按月计费套餐费用）" prop="dangwei" >
					<el-input v-model="ruleForm.dangwei" placeholder="档位（按月计费套餐费用）" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="国内流量" prop="guoneiliuliang" >
					<el-input v-model="ruleForm.guoneiliuliang" placeholder="国内流量" clearable  :readonly="ro.guoneiliuliang"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="国内流量" prop="guoneiliuliang" >
					<el-input v-model="ruleForm.guoneiliuliang" placeholder="国内流量" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="语音" prop="yuyin" >
					<el-input v-model="ruleForm.yuyin" placeholder="语音" clearable  :readonly="ro.yuyin"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="语音" prop="yuyin" >
					<el-input v-model="ruleForm.yuyin" placeholder="语音" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="套餐外流量" prop="taocanwailiuliang" >
					<el-input v-model="ruleForm.taocanwailiuliang" placeholder="套餐外流量" clearable  :readonly="ro.taocanwailiuliang"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="套餐外流量" prop="taocanwailiuliang" >
					<el-input v-model="ruleForm.taocanwailiuliang" placeholder="套餐外流量" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="套餐外语音" prop="taocanwaiyuyin" >
					<el-input v-model="ruleForm.taocanwaiyuyin" placeholder="套餐外语音" clearable  :readonly="ro.taocanwaiyuyin"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="套餐外语音" prop="taocanwaiyuyin" >
					<el-input v-model="ruleForm.taocanwaiyuyin" placeholder="套餐外语音" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="适用范围" prop="shiyongfanwei" >
					<el-input v-model="ruleForm.shiyongfanwei" placeholder="适用范围" clearable  :readonly="ro.shiyongfanwei"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="适用范围" prop="shiyongfanwei" >
					<el-input v-model="ruleForm.shiyongfanwei" placeholder="适用范围" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="销售渠道" prop="xiaoshouqudao" >
					<el-input v-model="ruleForm.xiaoshouqudao" placeholder="销售渠道" clearable  :readonly="ro.xiaoshouqudao"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="销售渠道" prop="xiaoshouqudao" >
					<el-input v-model="ruleForm.xiaoshouqudao" placeholder="销售渠道" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="合约要求" prop="heyueyaoqiu" >
					<el-input v-model="ruleForm.heyueyaoqiu" placeholder="合约要求" clearable  :readonly="ro.heyueyaoqiu"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="合约要求" prop="heyueyaoqiu" >
					<el-input v-model="ruleForm.heyueyaoqiu" placeholder="合约要求" readonly></el-input>
				</el-form-item>
				<el-form-item class="input" v-if="type!='info'"  label="地区" prop="diqu" >
					<el-input v-model="ruleForm.diqu" placeholder="地区" clearable  :readonly="ro.diqu"></el-input>
				</el-form-item>
				<el-form-item v-else class="input" label="地区" prop="diqu" >
					<el-input v-model="ruleForm.diqu" placeholder="地区" readonly></el-input>
				</el-form-item>
			</template>
			<el-form-item class="textarea" v-if="type!='info'" label="服务" prop="fuwu" >
				<el-input
					style="min-width: 200px; max-width: 600px;"
					type="textarea"
					:rows="8"
					placeholder="服务"
					v-model="ruleForm.fuwu" >
				</el-input>
			</el-form-item>
			<el-form-item v-else-if="ruleForm.fuwu" label="服务" prop="fuwu" >
				<span class="text">{{ruleForm.fuwu}}</span>
			</el-form-item>
			<el-form-item class="btn">
				<el-button class="btn3"  v-if="type!='info'" type="success" @click="onSubmit">
					<span class="icon iconfont icon-xihuan"></span>
					提交
				</el-button>
				<el-button class="btn4" v-if="type!='info'" type="success" @click="back()">
					<span class="icon iconfont icon-xihuan"></span>
					取消
				</el-button>
				<el-button class="btn5" v-if="type=='info'" type="success" @click="back()">
					<span class="icon iconfont icon-xihuan"></span>
					返回
				</el-button>
			</el-form-item>
		</el-form>
    

	</div>
</template>
<script>
	export default {
		data() {
			return {
				id: '',
				type: '',
			
			
				ro:{
					mingcheng : false,
					dangwei : false,
					guoneiliuliang : false,
					yuyin : false,
					taocanwailiuliang : false,
					taocanwaiyuyin : false,
					fuwu : false,
					shiyongfanwei : false,
					xiaoshouqudao : false,
					heyueyaoqiu : false,
					diqu : false,
				},
			
				ruleForm: {
					mingcheng: '',
					dangwei: '',
					guoneiliuliang: '',
					yuyin: '',
					taocanwailiuliang: '',
					taocanwaiyuyin: '',
					fuwu: '',
					shiyongfanwei: '',
					xiaoshouqudao: '',
					heyueyaoqiu: '',
					diqu: '',
				},
		

				rules: {
					mingcheng: [
						{ required: true, message: '名称不能为空', trigger: 'blur' },
					],
					dangwei: [
						{ required: true, message: '档位（按月计费套餐费用）不能为空', trigger: 'blur' },
					],
					guoneiliuliang: [
					],
					yuyin: [
					],
					taocanwailiuliang: [
					],
					taocanwaiyuyin: [
					],
					fuwu: [
					],
					shiyongfanwei: [
					],
					xiaoshouqudao: [
					],
					heyueyaoqiu: [
					],
					diqu: [
					],
				},
			};
		},
		props: ["parent"],
		computed: {



		},
		components: {
		},
		created() {
		},
		methods: {
			// 下载
			download(file){
				window.open(`${file}`)
			},
			// 初始化
			init(id,type) {
				if (id) {
					this.id = id;
					this.type = type;
				}
				if(this.type=='info'||this.type=='else'){
					this.info(id);
				}else if(this.type=='logistics'){
					this.logistics=false;
					this.info(id);
				}else if(this.type=='cross'){
					var obj = this.$storage.getObj('crossObj');
					for (var o in obj){
						if(o=='mingcheng'){
							this.ruleForm.mingcheng = obj[o];
							this.ro.mingcheng = true;
							continue;
						}
						if(o=='dangwei'){
							this.ruleForm.dangwei = obj[o];
							this.ro.dangwei = true;
							continue;
						}
						if(o=='guoneiliuliang'){
							this.ruleForm.guoneiliuliang = obj[o];
							this.ro.guoneiliuliang = true;
							continue;
						}
						if(o=='yuyin'){
							this.ruleForm.yuyin = obj[o];
							this.ro.yuyin = true;
							continue;
						}
						if(o=='taocanwailiuliang'){
							this.ruleForm.taocanwailiuliang = obj[o];
							this.ro.taocanwailiuliang = true;
							continue;
						}
						if(o=='taocanwaiyuyin'){
							this.ruleForm.taocanwaiyuyin = obj[o];
							this.ro.taocanwaiyuyin = true;
							continue;
						}
						if(o=='fuwu'){
							this.ruleForm.fuwu = obj[o];
							this.ro.fuwu = true;
							continue;
						}
						if(o=='shiyongfanwei'){
							this.ruleForm.shiyongfanwei = obj[o];
							this.ro.shiyongfanwei = true;
							continue;
						}
						if(o=='xiaoshouqudao'){
							this.ruleForm.xiaoshouqudao = obj[o];
							this.ro.xiaoshouqudao = true;
							continue;
						}
						if(o=='heyueyaoqiu'){
							this.ruleForm.heyueyaoqiu = obj[o];
							this.ro.heyueyaoqiu = true;
							continue;
						}
						if(o=='diqu'){
							this.ruleForm.diqu = obj[o];
							this.ro.diqu = true;
							continue;
						}
					}
				}
				// 获取用户信息
				this.$http({
					url: `${this.$storage.get('sessionTable')}/session`,
					method: "get"
				}).then(({ data }) => {
					if (data && data.code === 0) {
						var json = data.data;
					} else {
						this.$message.error(data.msg);
					}
				});
			
			},
			// 多级联动参数

			info(id) {
				this.$http({
					url: `taocanzifei/info/${id}`,
					method: "get"
				}).then(({ data }) => {
					if (data && data.code === 0) {
						this.ruleForm = data.data;
						//解决前台上传图片后台不显示的问题
						let reg=new RegExp('../../../upload','g')//g代表全部
					} else {
						this.$message.error(data.msg);
					}
				});
			},

			// 提交
			async onSubmit() {
var objcross = this.$storage.getObj('crossObj');
					await this.$refs["ruleForm"].validate(async valid => {
						if (valid) {
							if(this.type=='cross'){
								var statusColumnName = this.$storage.get('statusColumnName');
								var statusColumnValue = this.$storage.get('statusColumnValue');
								if(statusColumnName!='') {
									var obj = this.$storage.getObj('crossObj');
									if(statusColumnName && !statusColumnName.startsWith("[")) {
										for (var o in obj){
											if(o==statusColumnName){
												obj[o] = statusColumnValue;
											}
										}
										var table = this.$storage.get('crossTable');
										await this.$http({
											url: `${table}/update`,
											method: "post",
											data: obj
										}).then(({ data }) => {});
									}
								}
							}
							
							await this.$http({
								url: `taocanzifei/${!this.ruleForm.id ? "save" : "update"}`,
								method: "post",
								data: this.ruleForm
							}).then(async ({ data }) => {
								if (data && data.code === 0) {
									this.$message({
										message: "操作成功",
										type: "success",
										duration: 1500,
										onClose: () => {
											this.parent.showFlag = true;
											this.parent.addOrUpdateFlag = false;
											this.parent.taocanzifeiCrossAddOrUpdateFlag = false;
											this.parent.search();
											this.parent.contentStyleChange();
										}
									});
								} else {
									this.$message.error(data.msg);
								}
							});
						}
					});
			},
			// 获取uuid
			getUUID () {
				return new Date().getTime();
			},
			// 返回
			back() {
				this.parent.showFlag = true;
				this.parent.addOrUpdateFlag = false;
				this.parent.taocanzifeiCrossAddOrUpdateFlag = false;
				this.parent.contentStyleChange();
			},
		}
	};
</script>
<style lang="scss" scoped>
	.addEdit-block {
		padding: 30px;
	}
	.add-update-preview {
		border-radius: 12px;
		padding: 30px;
		background: rgba(255,255,255,0);
		border-color: #ddd;
		border-width: 1px;
		border-style: solid;
	}
	.amap-wrapper {
		width: 100%;
		height: 500px;
	}
	
	.search-box {
		position: absolute;
	}
	
	.el-date-editor.el-input {
		width: auto;
	}
	.add-update-preview /deep/ .el-form-item {
		border: 0px solid #eee;
		padding: 2px 20px;
		margin: 0 0 20pxpx 0;
		display: inline-block;
		width: 48%;
	}
	.add-update-preview .el-form-item /deep/ .el-form-item__label {
		padding: 0 10px 0 0;
		color: #666;
		font-weight: 500;
		width: 180px;
		font-size: 16px;
		line-height: 40px;
		text-align: right;
	}
	
	.add-update-preview .el-form-item /deep/ .el-form-item__content {
		margin-left: 180px;
	}
	.add-update-preview .el-form-item span.text {
		color: #666;
		font-weight: 500;
		display: inline-block;
		font-size: 16px;
		line-height: 40px;
	}
	
	.add-update-preview .el-input {
	}
	.add-update-preview .el-input /deep/ .el-input__inner {
		border: 0px solid #ccc;
		border-radius: 0px;
		padding: 0 12px;
		color: #666;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-input /deep/ .el-input__inner[readonly="readonly"] {
		border: 0px solid #ccc;
		cursor: not-allowed;
		border-radius: 0px;
		padding: 0 12px;
		color: #666;
		background: none;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-input-number {
		text-align: left;
	}
	.add-update-preview .el-input-number /deep/ .el-input__inner {
		text-align: left;
		border: 0px solid #ccc;
		border-radius: 0px;
		padding: 0 12px;
		color: #666;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-input-number /deep/ .is-disabled .el-input__inner {
		text-align: left;
		border: 0px solid #ccc;
		cursor: not-allowed;
		border-radius: 0px;
		padding: 0 12px;
		color: #666;
		background: none;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-input-number /deep/ .el-input-number__decrease {
		display: none;
	}
	.add-update-preview .el-input-number /deep/ .el-input-number__increase {
		display: none;
	}
	.add-update-preview .el-select {
		width: auto;
	}
	.add-update-preview .el-select /deep/ .el-input__inner {
		border: 0px solid #ccc;
		border-radius: 0px;
		padding: 0 10px;
		color: #666;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-select /deep/ .is-disabled .el-input__inner {
		border: 0;
		cursor: not-allowed;
		border-radius: 4px;
		padding: 0 10px;
		color: #666;
		background: none;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-date-editor {
		width: auto;
	}
	.add-update-preview .el-date-editor /deep/ .el-input__inner {
		border: 0px solid #ccc;
		border-radius: 0px;
		padding: 0 10px 0 30px;
		color: #666;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .el-date-editor /deep/ .el-input__inner[readonly="readonly"] {
		border: 0;
		cursor: not-allowed;
		border-radius: 0px;
		padding: 0 10px 0 30px;
		color: #666;
		background: none;
		width: auto;
		font-size: 16px;
		height: 34px;
	}
	.add-update-preview .viewBtn {
		border: 1px solid #ccc;
		cursor: pointer;
		border-radius: 0px;
		padding: 0 15px;
		margin: 0 20px 0 0;
		color: #666;
		background: linear-gradient(180deg, rgba(255,255,255,1) 0%, rgba(238,238,238,1) 100%);
		width: auto;
		font-size: 16px;
		line-height: 34px;
		height: 34px;
		.iconfont {
			margin: 0 2px;
			color: #666;
			font-size: 14px;
			height: 34px;
		}
	}
	.add-update-preview .viewBtn:hover {
		opacity: 0.8;
	}
	.add-update-preview .downBtn {
		border: 1px solid #ccc;
		cursor: pointer;
		border-radius: 0px;
		padding: 0 15px;
		margin: 0 20px 0 0;
		color: #666;
		background: linear-gradient(180deg, rgba(255,255,255,1) 0%, rgba(238,238,238,1) 100%);
		width: auto;
		font-size: 16px;
		line-height: 34px;
		height: 34px;
		.iconfont {
			margin: 0 2px;
			color: #666;
			font-size: 16px;
			height: 34px;
		}
	}
	.add-update-preview .downBtn:hover {
		opacity: 0.8;
	}
	.add-update-preview .unBtn {
		border: 0;
		cursor: not-allowed;
		border-radius: 4px;
		padding: 0 0px;
		margin: 0 20px 0 0;
		outline: none;
		color: #999;
		background: none;
		width: auto;
		font-size: 16px;
		line-height: 34px;
		height: 34px;
		.iconfont {
			margin: 0 2px;
			color: #fff;
			display: none;
			font-size: 14px;
			height: 34px;
		}
	}
	.add-update-preview .unBtn:hover {
		opacity: 0.8;
	}
	.add-update-preview /deep/ .el-upload--picture-card {
		background: transparent;
		border: 0;
		border-radius: 0;
		width: auto;
		height: auto;
		line-height: initial;
		vertical-align: middle;
	}
	
	.add-update-preview /deep/ .upload .upload-img {
		border: 0px solid #ccc;
		cursor: pointer;
		border-radius: 0px;
		color: #666;
		background: #fff;
		object-fit: cover;
		width: 90px;
		font-size: 24px;
		line-height: 60px;
		text-align: center;
		height: 60px;
	}
	
	.add-update-preview /deep/ .el-upload-list .el-upload-list__item {
		border: 0px solid #ccc;
		cursor: pointer;
		border-radius: 0px;
		color: #666;
		background: #fff;
		object-fit: cover;
		width: 90px;
		font-size: 24px;
		line-height: 60px;
		text-align: center;
		height: 60px;
	}
	
	.add-update-preview /deep/ .el-upload .el-icon-plus {
		border: 0px solid #ccc;
		cursor: pointer;
		border-radius: 0px;
		color: #666;
		background: #fff;
		object-fit: cover;
		width: 90px;
		font-size: 24px;
		line-height: 60px;
		text-align: center;
		height: 60px;
	}
	.add-update-preview /deep/ .el-upload__tip {
		color: #838fa1;
		font-size: 16px;
	}
	
	.add-update-preview .el-textarea /deep/ .el-textarea__inner {
		border: 0px solid #ccc;
		border-radius: 0px;
		padding: 12px;
		color: #666;
		background: #fff;
		width: auto;
		font-size: 16px;
		min-width: 400px;
		height: 120px;
	}
	.add-update-preview .el-textarea /deep/ .el-textarea__inner[readonly="readonly"] {
				border: 0;
				cursor: not-allowed;
				border-radius: 0px;
				padding: 12px;
				color: #666;
				background: none;
				width: auto;
				font-size: 16px;
				min-width: 400px;
				height: auto;
			}
	.add-update-preview .el-form-item.btn {
		padding: 0;
		margin: 20px 0 0;
		.btn1 {
			border: 0px solid #ccc;
			cursor: pointer;
			border-radius: 4px;
			padding: 0 10px;
			margin: 0 10px 0 0;
			color: #fff;
			background: #00ad45;
			width: auto;
			font-size: 16px;
			min-width: 110px;
			height: 40px;
			.iconfont {
				margin: 0 2px;
				color: #fff;
				display: none;
				font-size: 14px;
				height: 40px;
			}
		}
		.btn1:hover {
			opacity: 0.8;
		}
		.btn2 {
			border: 0px solid #ccc;
			cursor: pointer;
			border-radius: 4px;
			padding: 0 10px;
			margin: 0 10px 0 0;
			color: #fff;
			background: #00ad45;
			width: auto;
			font-size: 16px;
			min-width: 110px;
			height: 40px;
			.iconfont {
				margin: 0 2px;
				color: #fff;
				display: none;
				font-size: 14px;
				height: 34px;
			}
		}
		.btn2:hover {
			opacity: 0.8;
		}
		.btn3 {
			border: 0px solid #ccc;
			cursor: pointer;
			border-radius: 4px;
			padding: 0 10px;
			margin: 0 10px 0 0;
			color: #fff;
			background: #00ad45;
			width: auto;
			font-size: 16px;
			min-width: 110px;
			height: 40px;
			.iconfont {
				margin: 0 2px;
				color: #fff;
				display: none;
				font-size: 14px;
				height: 40px;
			}
		}
		.btn3:hover {
			opacity: 0.8;
		}
		.btn4 {
			border: 0px solid #ccc;
			cursor: pointer;
			border-radius: 4px;
			padding: 0 10px;
			margin: 0 10px 0 0;
			color: #fff;
			background: #00ad45;
			width: auto;
			font-size: 16px;
			min-width: 110px;
			height: 40px;
			.iconfont {
				margin: 0 2px;
				color: #fff;
				display: none;
				font-size: 14px;
				height: 40px;
			}
		}
		.btn4:hover {
			opacity: 0.8;
		}
		.btn5 {
			border: 0px solid #ccc;
			cursor: pointer;
			border-radius: 4px;
			padding: 0 10px;
			margin: 0 10px 0 0;
			color: #fff;
			background: #00ad45;
			width: auto;
			font-size: 16px;
			min-width: 110px;
			height: 40px;
			.iconfont {
				margin: 0 2px;
				color: #fff;
				display: none;
				font-size: 14px;
				height: 40px;
			}
		}
		.btn5:hover {
			opacity: 0.8;
		}
	}
</style>
