<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kr9l7gbgs.css';
import '../../css/e/e-sz0-b2b.css';
import '../../css/o/ohhz_s35v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kr9l7gbgs"/><path class="e-sz0-b2b"/><path class="ohhz_s35v"/><path class="kr9l7gbgs"/><path class="e-sz0-b2b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lamp-duotone" /></template>
