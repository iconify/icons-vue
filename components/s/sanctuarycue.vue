<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vpjbdsbmo.css';
import '../../css/p/pfyzebb1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="vpjbdsbmo"/><path class="pfyzebb1q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sanctuarycue" /></template>
