<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hkqa_uvey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hkqa_uvey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-x" /></template>
