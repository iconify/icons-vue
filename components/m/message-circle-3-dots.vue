<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hkqtzccth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hkqtzccth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-3-dots" /></template>
