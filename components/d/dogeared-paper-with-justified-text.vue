<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j3frc-bsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="j3frc-bsc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper-with-justified-text" /></template>
