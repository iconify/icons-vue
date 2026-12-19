<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qqxse7o2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qqxse7o2n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:diamonds-bold" /></template>
