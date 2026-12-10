<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sd8m2-b2e.css';
import '../../css/x/x4b-mqqlh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="sd8m2-b2e"/><path class="x4b-mqqlh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:oh-my-cpa-light" /></template>
