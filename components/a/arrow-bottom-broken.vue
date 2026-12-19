<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vte-zdhbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vte-zdhbr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-bottom-broken" /></template>
