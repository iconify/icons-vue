<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_nr0nb4d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="j_nr0nb4d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:hourglass-slash-thin" /></template>
