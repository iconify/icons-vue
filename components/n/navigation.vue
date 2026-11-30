<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/reb45gbfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="reb45gbfp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:navigation" /></template>
