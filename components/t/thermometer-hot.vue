<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-cqh0dzg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-cqh0dzg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:thermometer-hot" /></template>
