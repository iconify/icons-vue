<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yzlgo-bic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yzlgo-bic"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:klique-light" /></template>
