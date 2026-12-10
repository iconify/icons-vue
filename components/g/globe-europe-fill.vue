<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qkdn52bef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="qkdn52bef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-europe-fill" /></template>
