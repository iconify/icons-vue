<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0hvosbyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0hvosbyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:avalanche-avax-bold" /></template>
