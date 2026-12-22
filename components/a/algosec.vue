<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/semzmfbpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="semzmfbpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:algosec" /></template>
