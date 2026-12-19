<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sb5-2lk4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sb5-2lk4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:circuit-wire-crossing-solid" /></template>
