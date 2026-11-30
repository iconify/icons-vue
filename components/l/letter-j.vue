<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jssy2ih5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jssy2ih5l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-j" /></template>
