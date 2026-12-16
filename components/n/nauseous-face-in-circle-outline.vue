<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a2i29tl_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="a2i29tl_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:nauseous-face-in-circle-outline" /></template>
