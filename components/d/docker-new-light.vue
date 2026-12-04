<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r70pcccyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":1252,"height":757.78};
const content = `<path class="r70pcccyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:docker-new-light" /></template>
