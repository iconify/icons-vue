<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gpo3xx26j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="gpo3xx26j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:surprised-face-with-x-eyes-in-circle" /></template>
