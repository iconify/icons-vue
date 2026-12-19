<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t03uxhbdw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t03uxhbdw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:quote-down-square-bold" /></template>
