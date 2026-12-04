<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4_rs5bmq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="m4_rs5bmq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sitewatcher-light" /></template>
