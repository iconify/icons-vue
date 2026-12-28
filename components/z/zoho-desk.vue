<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yv9xvfb8z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yv9xvfb8z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:zoho-desk" /></template>
