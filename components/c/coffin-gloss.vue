<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cb02r3d7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cb02r3d7d wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:coffin-gloss" /></template>
