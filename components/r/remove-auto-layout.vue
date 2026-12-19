<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pmnux9b6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pmnux9b6p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:remove-auto-layout" /></template>
