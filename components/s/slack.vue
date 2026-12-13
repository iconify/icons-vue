<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3pb5ng0a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3pb5ng0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:slack" /></template>
