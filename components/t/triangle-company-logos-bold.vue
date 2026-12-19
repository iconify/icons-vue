<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ublt9kb1d.css';
import '../../css/o/o4bzg1bsh.css';
import '../../css/e/e_z8tccin.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ublt9kb1d"/><path class="o4bzg1bsh"/><path class="e_z8tccin"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:triangle-company-logos-bold" /></template>
