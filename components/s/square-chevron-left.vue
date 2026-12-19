<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kg33cxb2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kg33cxb2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-left" /></template>
