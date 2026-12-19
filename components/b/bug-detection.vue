<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qpd8zabod.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qpd8zabod"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bug-detection" /></template>
