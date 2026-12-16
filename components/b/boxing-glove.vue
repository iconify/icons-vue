<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/d/db1icxbxv.css';
import '../../css/w/whrwbdbzq.css';
import '../../css/w/wehagntaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="db1icxbxv"/><path class="whrwbdbzq"/><path class="wehagntaz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:boxing-glove" /></template>
