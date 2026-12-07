<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wf83ikz_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wf83ikz_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:baseball" /></template>
