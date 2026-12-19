<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t10_cr89y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t10_cr89y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-2" /></template>
