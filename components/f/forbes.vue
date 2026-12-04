<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ra-4k1bxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":200,"height":54};
const content = `<path class="ra-4k1bxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:forbes" /></template>
