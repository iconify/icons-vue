<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r1f_q2bgy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r1f_q2bgy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-disscount-bold" /></template>
