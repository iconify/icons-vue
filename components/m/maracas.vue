<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jick3p7ef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="jick3p7ef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:maracas" /></template>
