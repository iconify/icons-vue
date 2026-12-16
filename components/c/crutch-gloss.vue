<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvgs8cbhd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvgs8cbhd wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:crutch-gloss" /></template>
