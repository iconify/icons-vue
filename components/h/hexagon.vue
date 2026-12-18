<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u-nd2nbhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u-nd2nbhw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:hexagon" /></template>
