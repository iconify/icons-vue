<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mka2hxb3d.css';
import '../../css/p/pu565ttxl.css';
import '../../css/b/b9_8h6boy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mka2hxb3d"/><path class="pu565ttxl"/><path class="b9_8h6boy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:coin-twotone" /></template>
