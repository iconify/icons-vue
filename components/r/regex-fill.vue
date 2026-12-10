<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtcpbccej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="qtcpbccej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:regex-fill" /></template>
