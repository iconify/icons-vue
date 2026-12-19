<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mf5oedbcs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mf5oedbcs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-lightning-2" /></template>
