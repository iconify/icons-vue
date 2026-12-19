<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8d7mmbyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8d7mmbyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-search" /></template>
