<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ox5wm2jij.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ox5wm2jij"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:a-arrow-up-solid" /></template>
