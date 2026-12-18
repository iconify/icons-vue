<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jfr4_ybyr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="jfr4_ybyr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:open-ondemand-dark" /></template>
