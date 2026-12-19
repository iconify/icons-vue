<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ob7yf1aqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ob7yf1aqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-exclamation-mark" /></template>
