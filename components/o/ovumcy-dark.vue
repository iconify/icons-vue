<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uz3hdgmrs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="uz3hdgmrs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:ovumcy-dark" /></template>
