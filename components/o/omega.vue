<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/edgrk9bsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":254,"height":135};
const content = `<path class="edgrk9bsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:omega" /></template>
