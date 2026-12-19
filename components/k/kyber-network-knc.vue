<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/z/z8tghtbeo.css';
import '../../css/g/gbe94dbeu.css';
import '../../css/j/j5olosbog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="z8tghtbeo"/><path class="gbe94dbeu"/><path class="j5olosbog"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:kyber-network-knc" /></template>
