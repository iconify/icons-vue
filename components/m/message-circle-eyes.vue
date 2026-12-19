<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q30zs9q0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q30zs9q0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-eyes" /></template>
