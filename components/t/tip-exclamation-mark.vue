<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ol1w8mbsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ol1w8mbsz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tip-exclamation-mark" /></template>
