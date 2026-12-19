<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ffk63zb8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ffk63zb8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-right" /></template>
