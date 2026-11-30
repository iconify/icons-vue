<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pasb4sbao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="pasb4sbao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:3x3-grid" /></template>
