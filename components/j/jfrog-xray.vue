<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qlqc-wb2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="qlqc-wb2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-xray" /></template>
