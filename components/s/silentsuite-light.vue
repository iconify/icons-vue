<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ndwl2gjjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ndwl2gjjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:silentsuite-light" /></template>
