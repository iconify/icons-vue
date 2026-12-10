<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r1gxkr80b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="r1gxkr80b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-pin-light" /></template>
