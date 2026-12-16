<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/oy5kuqbeg.css';
import '../../css/v/vw7zt4_3y.css';
import '../../css/r/rirh95sri.css';
import '../../css/g/gfub-sbsw.css';
import '../../css/g/gfhhpg7cn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="oy5kuqbeg wm-k"/><path class="vw7zt4_3y wm-shadow"/><path class="rirh95sri wm-k"/><path class="gfub-sbsw wm-k"/><path class="gfhhpg7cn wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lasso-engrave" /></template>
