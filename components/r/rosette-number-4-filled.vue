<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yw8fjzbst.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yw8fjzbst"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-4-filled" /></template>
