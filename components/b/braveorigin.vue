<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpghcpa7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpghcpa7f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:braveorigin" /></template>
