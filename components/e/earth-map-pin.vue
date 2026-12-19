<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sfq1mxd2b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sfq1mxd2b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-map-pin" /></template>
