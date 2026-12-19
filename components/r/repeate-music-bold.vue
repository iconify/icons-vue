<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gqp5zskzw.css';
import '../../css/p/pj57nkbqu.css';
import '../../css/h/hayjoji8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gqp5zskzw"/><path class="pj57nkbqu"/><path class="hayjoji8i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:repeate-music-bold" /></template>
