<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zdpxkzbhy.css';
import '../../css/h/hl44c59gt.css';
import '../../css/c/clwa10b9i.css';
import '../../css/r/rax3dpgbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="zdpxkzbhy"/><path class="hl44c59gt wm-a"/><path class="clwa10b9i wm-k"/><path class="rax3dpgbf wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-heart-sketch" /></template>
