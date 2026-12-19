<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ys90jqhqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ys90jqhqr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:flash-circle-essetional-bold" /></template>
