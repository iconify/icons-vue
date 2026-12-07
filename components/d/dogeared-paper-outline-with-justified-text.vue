<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtournckp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="gtournckp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper-outline-with-justified-text" /></template>
