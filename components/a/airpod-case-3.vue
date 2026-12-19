<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpn1ucbmm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zpn1ucbmm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:airpod-case-3" /></template>
