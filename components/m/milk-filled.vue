<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/t/txue3h1xm.css';
import '../../css/m/m-l99vb4a.css';
import '../../css/y/yuf9zwh7j.css';
import '../../css/c/cgb9s1byn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGBEyZIe1p" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="txue3h1xm"/></mask><g mask="url(#SVGBEyZIe1p)"><path class="m-l99vb4a"/></g><path class="yuf9zwh7j"/><path class="cgb9s1byn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:milk-filled" /></template>
