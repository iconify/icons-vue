<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yotjn3fdn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yotjn3fdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-triangle-down" /></template>
