<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osv75gbcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osv75gbcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-in-center-down" /></template>
