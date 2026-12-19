<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tocjribdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tocjribdy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-ease-out" /></template>
