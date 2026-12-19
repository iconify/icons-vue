<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hfo3efbmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hfo3efbmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:orchestrator" /></template>
