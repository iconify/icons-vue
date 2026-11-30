<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zbieg4biu.css';
import '../../css/l/lmmfbo2mt.css';
import '../../css/t/t2qnvgbqi.css';
import '../../css/a/axrnp4b4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zbieg4biu"/><path class="lmmfbo2mt"/><path class="t2qnvgbqi"/><path class="axrnp4b4f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gallery-vertical-end-filled" /></template>
