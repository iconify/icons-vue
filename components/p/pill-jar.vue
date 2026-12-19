<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mzutfhtey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mzutfhtey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pill-jar" /></template>
