<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r509n3b5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r509n3b5m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:voice-isolation-solid" /></template>
