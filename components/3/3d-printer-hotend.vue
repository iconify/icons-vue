<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jliqbyerc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jliqbyerc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:3d-printer-hotend" /></template>
