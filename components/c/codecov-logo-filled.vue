<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u31yvrebt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u31yvrebt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codecov-logo-filled" /></template>
