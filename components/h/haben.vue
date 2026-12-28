<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_9pox2ct.css';
import '../../css/f/fegh_1i6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="o_9pox2ct"/><path class="fegh_1i6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:haben" /></template>
