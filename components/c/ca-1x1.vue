<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rwzjngtyq.css';
import '../../css/d/davv8thyj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="rwzjngtyq"/><path class="davv8thyj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ca-1x1" /></template>
