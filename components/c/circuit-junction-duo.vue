<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gsmpurb7f.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v0kzfyewf.css';
import '../../css/x/xmc5dccxv.css';
import '../../css/p/p7_tnxbua.css';
import '../../css/u/urc4w_z4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gsmpurb7f secondary"/><g class="dt0cm9dhy primary"><path class="v0kzfyewf"/><path class="xmc5dccxv"/><path class="p7_tnxbua"/><path class="urc4w_z4t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:circuit-junction-duo" /></template>
