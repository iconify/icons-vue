<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tazj1g0fu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tazj1g0fu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:currency-dollar-simple" /></template>
