<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t6pbegb1n.css';
import '../../css/i/i1uew6b0p.css';
import '../../css/h/heyksv45q.css';
import '../../css/r/rdzqzfl2t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t6pbegb1n"/><path class="i1uew6b0p"/><path class="heyksv45q"/><path class="rdzqzfl2t"/><path class="i1uew6b0p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mouse-left-duotone" /></template>
