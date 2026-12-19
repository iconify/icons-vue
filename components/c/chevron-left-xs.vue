<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h7m6k3bto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h7m6k3bto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-left-xs" /></template>
