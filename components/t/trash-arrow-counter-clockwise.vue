<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sathukxqq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="sathukxqq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-counter-clockwise" /></template>
