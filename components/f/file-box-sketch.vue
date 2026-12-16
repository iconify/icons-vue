<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jolsm6b2v.css';
import '../../css/t/ttr577bep.css';
import '../../css/l/lmxf25qvi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jolsm6b2v wm-a"/><path class="ttr577bep wm-k"/><path class="lmxf25qvi wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-box-sketch" /></template>
