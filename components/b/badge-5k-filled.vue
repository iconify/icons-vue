<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mv8ctvnun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mv8ctvnun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:badge-5k-filled" /></template>
