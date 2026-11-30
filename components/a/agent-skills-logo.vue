<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ug5_zob_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ug5_zob_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:agent-skills-logo" /></template>
