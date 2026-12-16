<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r4s0wkbbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r4s0wkbbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:binance" /></template>
