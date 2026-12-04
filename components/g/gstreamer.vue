<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ine5ij58y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ine5ij58y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:gstreamer" /></template>
