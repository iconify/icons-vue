<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/r/rwa6vjbzp.css';
import '../../css/x/x1eka8bll.css';
import '../../css/g/gv5636b4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="rwa6vjbzp"/><path class="x1eka8bll"/><path class="gv5636b4c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:stroke-width" /></template>
