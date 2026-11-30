<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opvpai24m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="opvpai24m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:abstract-logo" /></template>
