<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjbkziboi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":2176,"height":831,"left":40};
const content = `<path class="rjbkziboi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:spacexai-dark" /></template>
