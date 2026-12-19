<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/atgo7wbsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="atgo7wbsc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:import-3-bold" /></template>
