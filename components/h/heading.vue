<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/noqbuobox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="noqbuobox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:heading" /></template>
