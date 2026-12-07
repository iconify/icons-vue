<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbg3y6t9k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="vbg3y6t9k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-0" /></template>
