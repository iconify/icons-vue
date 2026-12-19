<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfaev8bto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfaev8bto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-right-line" /></template>
