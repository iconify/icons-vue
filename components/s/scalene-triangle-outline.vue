<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q3td4qdsi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="q3td4qdsi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:scalene-triangle-outline" /></template>
