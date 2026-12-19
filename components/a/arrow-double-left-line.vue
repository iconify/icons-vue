<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwua8m75s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwua8m75s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-left-line" /></template>
