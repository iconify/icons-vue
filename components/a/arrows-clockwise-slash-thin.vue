<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sbflvkgkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="sbflvkgkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:arrows-clockwise-slash-thin" /></template>
