<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dr3f19bzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dr3f19bzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:send-horizontal" /></template>
