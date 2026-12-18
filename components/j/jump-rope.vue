<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r0n-72byn.css';
import '../../css/d/de5z9ab9t.css';
import '../../css/p/p18vgsr-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="r0n-72byn"/><rect class="de5z9ab9t"/><path class="p18vgsr-x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:jump-rope" /></template>
