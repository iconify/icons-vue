<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nnysqobex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nnysqobex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-center-right" /></template>
