<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wnbtjs8_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="wnbtjs8_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-plus-thin" /></template>
