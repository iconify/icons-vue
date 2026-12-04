<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vic-yr3wf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="vic-yr3wf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:hostinger" /></template>
