<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/j/jf08cwbtw.css';
import '../../css/z/zfo3ivb0t.css';
import '../../css/y/y1_am-bmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="jf08cwbtw"/><path class="zfo3ivb0t"/><path class="y1_am-bmp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:castle" /></template>
