<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fq444wb_z.css';
import '../../css/e/eovktwpbq.css';
import '../../css/z/zmo17s74k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fq444wb_z"/><path class="eovktwpbq"/><path class="zmo17s74k"/><path class="eovktwpbq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-heart-duotone" /></template>
