<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ne_s9oxbj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ne_s9oxbj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:x-octagon-light" /></template>
