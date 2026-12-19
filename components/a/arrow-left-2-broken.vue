<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxtadibcs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nxtadibcs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-left-2-broken" /></template>
