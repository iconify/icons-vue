<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qkkn2novd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="qkkn2novd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:route-thin" /></template>
