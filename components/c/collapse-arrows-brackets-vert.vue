<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpb04eb6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zpb04eb6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-arrows-brackets-vert" /></template>
