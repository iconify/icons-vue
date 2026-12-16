<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cptlgzbpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="cptlgzbpm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:smiling-face-in-circle" /></template>
