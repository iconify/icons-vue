<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mwl296w5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":836,"height":498};
const content = `<path class="mwl296w5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:grupay" /></template>
