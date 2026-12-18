<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rvet2_0nb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rvet2_0nb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:settings-01-solid" /></template>
