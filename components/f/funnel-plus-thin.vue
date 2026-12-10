<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r7pqp1bfc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="r7pqp1bfc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:funnel-plus-thin" /></template>
