<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k83pjbbah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k83pjbbah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:golang-solid" /></template>
