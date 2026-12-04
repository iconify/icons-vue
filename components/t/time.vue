<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zeal38-ih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":298,"height":92.321};
const content = `<path class="zeal38-ih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:time" /></template>
