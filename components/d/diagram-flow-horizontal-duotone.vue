<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/j/jpa79kean.css';
import '../../css/g/gmjz-mbjh.css';
import '../../css/r/rsqk80boi.css';
import '../../css/g/gzbhqccmp.css';
import '../../css/e/eikajebrj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="jpa79kean"/><path class="gmjz-mbjh"/><path class="rsqk80boi"/><path class="gzbhqccmp"/><path class="eikajebrj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:diagram-flow-horizontal-duotone" /></template>
