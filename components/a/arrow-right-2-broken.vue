<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/id75_sbvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="id75_sbvt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-right-2-broken" /></template>
