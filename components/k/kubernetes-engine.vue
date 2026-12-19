<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d3hnlbb9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d3hnlbb9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:kubernetes-engine" /></template>
