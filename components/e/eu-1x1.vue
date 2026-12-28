<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ieyn-bn4v.css';
import '../../css/f/ftre8kjbt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ieyn-bn4v"/><path class="ftre8kjbt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:eu-1x1" /></template>
