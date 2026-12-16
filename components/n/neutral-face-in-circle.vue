<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjayicb6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="rjayicb6h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:neutral-face-in-circle" /></template>
