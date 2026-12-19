<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pku8rzbun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pku8rzbun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-arrow-right" /></template>
