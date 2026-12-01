<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9l5iwbav.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9l5iwbav"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:smart-home-filled" /></template>
