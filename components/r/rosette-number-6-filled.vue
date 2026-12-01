<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nio6o1b4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nio6o1b4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-6-filled" /></template>
