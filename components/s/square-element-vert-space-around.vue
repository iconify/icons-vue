<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v2czajbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v2czajbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-vert-space-around" /></template>
