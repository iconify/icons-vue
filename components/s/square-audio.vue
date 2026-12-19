<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qyrwczayd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qyrwczayd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-audio" /></template>
