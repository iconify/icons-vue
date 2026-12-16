<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a50e49-8s.css';
import '../../css/y/ym4959b0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="a50e49-8s"/><path class="ym4959b0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:temps" /></template>
