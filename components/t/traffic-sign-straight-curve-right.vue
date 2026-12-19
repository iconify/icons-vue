<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nwf8-ab6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nwf8-ab6d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-straight-curve-right" /></template>
