<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxgfr_ylo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nxgfr_ylo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-vert-tc" /></template>
