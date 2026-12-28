<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l2a4t9b8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l2a4t9b8n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:person-running" /></template>
