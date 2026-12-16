<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nkbe0hbjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nkbe0hbjr wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:clover-gloss" /></template>
