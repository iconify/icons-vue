<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rttpm5tdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rttpm5tdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-check" /></template>
