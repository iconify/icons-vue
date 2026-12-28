<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wz5qu33sj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="wz5qu33sj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:logshed-dark" /></template>
