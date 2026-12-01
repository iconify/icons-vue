<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/roql1_bli.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="roql1_bli"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-sad-squint-filled" /></template>
