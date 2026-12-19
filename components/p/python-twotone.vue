<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/ro_2__bng.css';
import '../../css/c/cmg42h2qh.css';
import '../../css/f/fneegacss.css';
import '../../css/e/eq3ogkndm.css';
import '../../css/j/j4a6qy6fo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ro_2__bng"/><path class="cmg42h2qh"/><path class="fneegacss"/><path class="eq3ogkndm"/><path class="j4a6qy6fo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:python-twotone" /></template>
