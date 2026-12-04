<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfl33bpsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":250,"height":88};
const content = `<path class="pfl33bpsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:asics" /></template>
