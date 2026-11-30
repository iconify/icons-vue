<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vtgcb8y9i.css';
import '../../css/o/ocu2cobvh.css';
import '../../css/q/qybiu8blu.css';
import '../../css/b/bpaln85ay.css';
import '../../css/z/zjobc_3ig.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vtgcb8y9i"/><path class="ocu2cobvh"/><path class="qybiu8blu"/><path class="bpaln85ay"/><path class="zjobc_3ig"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gpu" /></template>
