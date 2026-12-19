<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vza4grbgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vza4grbgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-circle-diagonal-line-fliped" /></template>
