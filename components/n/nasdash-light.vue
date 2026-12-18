<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jrr0fmb-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="jrr0fmb-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:nasdash-light" /></template>
