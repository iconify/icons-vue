<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvf_atimf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvf_atimf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:slice-filled" /></template>
