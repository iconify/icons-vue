<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kqcq_obao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kqcq_obao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-audio" /></template>
