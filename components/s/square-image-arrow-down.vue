<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uio2bwg0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uio2bwg0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-arrow-down" /></template>
