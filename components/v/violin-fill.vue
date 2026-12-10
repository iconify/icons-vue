<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ud6rayb-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ud6rayb-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:violin-fill" /></template>
