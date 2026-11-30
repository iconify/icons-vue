<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv-mm3d0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nv-mm3d0s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:playcanvas-logo" /></template>
