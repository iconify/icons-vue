<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wfeb6cbtw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfeb6cbtw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:app-window-plus" /></template>
