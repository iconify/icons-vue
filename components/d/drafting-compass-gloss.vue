<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezn_jbc-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezn_jbc-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:drafting-compass-gloss" /></template>
