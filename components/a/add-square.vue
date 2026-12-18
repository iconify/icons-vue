<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/t/t6fh4vq2b.css';
import '../../css/z/zbm-99brt.css';
import '../../css/y/yl6o83_mn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="t6fh4vq2b"/><path class="zbm-99brt"/><path class="yl6o83_mn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:add-square" /></template>
