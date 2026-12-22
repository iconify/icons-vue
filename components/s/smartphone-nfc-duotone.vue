<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/x/xls0r_81i.css';
import '../../css/h/hx7pcrbbz.css';
import '../../css/q/q9-oiab3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="xls0r_81i"/><path class="hx7pcrbbz"/><path class="q9-oiab3d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:smartphone-nfc-duotone" /></template>
